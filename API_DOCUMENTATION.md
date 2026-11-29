# AegisZT — API Documentation

Interactive OpenAPI/Swagger documentation is automatically served by FastAPI at:
- **Swagger UI:** `http://127.0.0.1:8000/docs`
- **ReDoc:** `http://127.0.0.1:8000/redoc`
- **OpenAPI JSON:** `http://127.0.0.1:8000/openapi.json`

All protected endpoints require a valid JWT token in the `Authorization: Bearer <token>` header. Every request undergoes **Zero Trust Continuous Verification** (JWT signature, active SQLite session check, account status check, bound device quarantine check, and session risk ceiling check).

---

## 1. Health
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/health` | Public | Returns API health and simulation mode status. |

## 2. Authentication & Session Lifecycle
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/auth/demo-devices` | Public | Lists sample registered device fingerprints for login attestation demo. |
| `POST` | `/api/auth/login` | Public | Authenticates user, validates bound device trust, scores initial login risk, creates SQLite session, and returns signed JWT. |
| `GET` | `/api/auth/me` | Bearer | Returns active user profile, bound device posture, and session risk state. |
| `POST` | `/api/auth/logout` | Bearer | Immediately revokes the active JWT session in SQLite. |

## 3. Dashboard Telemetry
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/dashboard/overview` | Bearer | Aggregated KPI summary, risk trend timeline, risk classification distribution, per-segment access decisions, and recent events. |

## 4. User Management (RBAC)
| Method | Endpoint | Roles | Description |
|---|---|---|---|
| `GET` | `/api/users` | Any authenticated | Lists all user identities. |
| `POST` | `/api/users` | `admin` | Creates a new user identity with PBKDF2-SHA256 password hash. |
| `PATCH` | `/api/users/{user_id}` | `admin` | Updates role, segment, MFA flag, or status (suspending revokes active sessions). |
| `DELETE` | `/api/users/{user_id}` | `admin` | Deletes a user identity (cannot delete self). |

## 5. Device Verification & Management
| Method | Endpoint | Roles | Description |
|---|---|---|---|
| `GET` | `/api/devices` | Any authenticated | Lists registered devices and compliance posture scores. |
| `POST` | `/api/devices` | `admin`, `security_analyst` | Registers a new managed device with generated fingerprint. |
| `PATCH` | `/api/devices/{device_id}` | `admin`, `security_analyst` | Updates device compliance flags or trust status. |
| `POST` | `/api/devices/{device_id}/verify` | `admin`, `security_analyst` | Runs live 4-point Zero Trust posture verification (`disk_encrypted`, `edr_active`, `os_patched`, `cert_valid`). |
| `POST` | `/api/devices/{device_id}/quarantine` | `admin`, `security_analyst` | Quarantines endpoint and immediately revokes all active sessions bound to it. |

## 6. Access Policies (Microsegmentation)
| Method | Endpoint | Roles | Description |
|---|---|---|---|
| `GET` | `/api/policies` | Any authenticated | Lists all priority-ordered microsegmentation policies. |
| `POST` | `/api/policies` | `admin`, `security_analyst` | Creates a new policy (`ALLOW`, `DENY`, or `STEP_UP_MFA`). |
| `PATCH` | `/api/policies/{policy_id}` | `admin`, `security_analyst` | Updates or enables/disables an existing policy. |
| `DELETE` | `/api/policies/{policy_id}` | `admin` | Deletes an access policy. |

## 7. Interactive Microsegmentation Simulator
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/microsegmentation/segments` | Bearer | Returns the 5 simulated segments (`Admin`, `Employee`, `Finance`, `Guest`, `Database`) with endpoints and policy links. |
| `POST` | `/api/microsegmentation/simulate` | Bearer | Evaluates a simulated cross-segment access request and returns source/destination segment, role, applied policy, decision (`ALLOW` / `DENY` / `STEP_UP_MFA`), risk score, and reason. |
| `GET` | `/api/microsegmentation/history` | Bearer | Returns recent simulation logs. |

## 8. AI-Assisted Security Risk Assessment
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/risk/assessments` | Bearer | Lists historical AI risk assessments (optional `?risk_level=low\|medium\|high`). |
| `POST` | `/api/risk/analyze` | Bearer | Runs 6-factor explainable AI risk analysis on an authentication/access event and returns factor breakdowns + natural-language justification. |
| `POST` | `/api/risk/generate-synthetic` | Bearer | Generates and scores a synthetic event (optional `?target_level=low\|medium\|high`). |

## 9. Continuous Verification, Security Monitoring & Audit Logs
| Method | Endpoint | Roles | Description |
|---|---|---|---|
| `GET` | `/api/sessions` | Any authenticated | Lists active and revoked JWT sessions with continuous check counters. |
| `POST` | `/api/sessions/verify` | Any authenticated | Executes continuous verification on the caller's active session; auto-revokes JWT if risk exceeds threshold or anomaly detected. |
| `POST` | `/api/sessions/{session_id}/revoke` | `admin`, `security_analyst` | Manually revokes an active session. |
| `GET` | `/api/monitoring/events` | Any authenticated | Lists security events (optional `?severity=` and `?resolved=`). |
| `PATCH` | `/api/monitoring/events/{event_id}/resolve` | `admin`, `security_analyst` | Marks a security alert as resolved. |
| `GET` | `/api/monitoring/audit-logs` | Any authenticated | Lists SHA-256 hash-chained tamper-evident audit logs. |
