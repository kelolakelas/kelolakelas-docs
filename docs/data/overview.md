# Data ownership overview

Each stateful service opens its own PostgreSQL database; migrations define the schema. The identity repository also contains financial/wallet-style tables, while the active billing service owns the payment transaction/subscription tables. This overlap is an observed ownership ambiguity, not a cross-database relationship.

| Database owner | Main entities | Cross-system IDs stored without DB FK |
|---|---|---|
| Identity | users, auth_sessions, auth_refresh_tokens (migration `000018`, KEL-300), user_device_tokens (migration `000019`, KEL-304), tenants, roles, permissions, memberships, invitations, identity financial records | none required internally; tenant/user IDs are canonical source |
| Academic | categories, classes, students, enrollments, schedules/sessions, attendance, notes, reports | tenant, parent, tutor, reporter IDs |
| Billing | vouchers, wallets, bank accounts, subscriptions, transactions, ledger, withdrawals | tenant, parent, student, enrollment IDs |
| Chat | conversations, messages, conversation_reads, push_notification_outbox (migration `chat/000005`, KEL-305) | tenant, parent, member, subject, enrollment, transaction IDs |

See detailed migration-based pages: [identity schema](identity-schema.md), [academic schema](academic-schema.md), [billing schema](billing-schema.md).
