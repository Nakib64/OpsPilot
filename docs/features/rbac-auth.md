# Feature: RBAC & Authentication

## Overview

Role-Based Access Control (RBAC) ensures that users can only do what their role permits. Authentication proves who the user is. These are separate concerns that work together.

---

## Roles

| Role | Description | Permitted actions |
|---|---|---|
| `admin` | Full platform access | Everything, plus user management |
| `engineer` | Day-to-day operations | Submit tickets, approve actions, close incidents |
| `viewer` | Read-only access | View incidents, reports, and audit logs |

---

## Authentication Flow (JWT)

```
1. POST /auth/login { email, password }
2. NestJS verifies password against bcrypt hash
3. NestJS signs JWT: { sub: userId, email, role, exp: now+24h }
4. Client stores JWT (memory or httpOnly cookie — not localStorage)
5. Client sends: Authorization: Bearer <token> on every request
6. JwtAuthGuard verifies signature and expiry
7. RolesGuard checks the role claim against the required role
```

---

## NestJS Implementation

### JWT Strategy

```typescript
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get('JWT_SECRET'),
    });
  }

  async validate(payload: any) {
    return { userId: payload.sub, email: payload.email, role: payload.role };
  }
}
```

### Roles Guard

```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.get<string[]>('roles', context.getHandler());
    if (!requiredRoles) return true;  // No role restriction

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.includes(user.role);
  }
}
```

### Usage on Endpoints

```typescript
@Post(':id/close')
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('engineer', 'admin')
async closeIncident(@Param('id') id: string, @Request() req) {
  return this.incidentsService.close(id, req.user.userId);
}

@Post(':id/decide')
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('engineer', 'admin')  // Viewers explicitly excluded
async decideApproval(@Param('id') id: string, @Body() dto: DecideApprovalDto, @Request() req) {
  return this.approvalsService.decide(id, req.user.userId, dto);
}
```

---

## Service-to-Service Authentication

FastAPI calls NestJS for internal operations (create approval, update incident status). This uses a pre-shared secret, not a user JWT:

```python
# ai-service/src/clients/nestjs_client.py
INTERNAL_SECRET = settings.internal_service_secret

async def create_approval(action_proposal: dict) -> dict:
    response = await http_client.post(
        f"{NESTJS_URL}/internal/approvals",
        json=action_proposal,
        headers={"X-Internal-Secret": INTERNAL_SECRET},
    )
    return response.json()
```

```typescript
// NestJS internal middleware
@Injectable()
export class InternalSecretGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    return request.headers['x-internal-secret'] === process.env.INTERNAL_SERVICE_SECRET;
  }
}
```

**Important:** Service-to-service auth allows NestJS to trust requests from FastAPI. It does NOT allow FastAPI to approve actions on behalf of a human user. The approval endpoint uses user JWT, not the internal secret.
