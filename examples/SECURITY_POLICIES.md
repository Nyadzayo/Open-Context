# Security Policies

## Data protection

1. Never log sensitive data:
   - Do not log passwords, tokens, API keys, or card numbers
   - Redact sensitive fields in error logs
   - Use structured logging with appropriate log levels
2. File upload security:
   - Validate file extensions against whitelist
   - Check file size limits
   - Store files outside web root with restricted access
3. Database security:
   - Use parameterized queries (ORMs handle this)
   - Encrypt sensitive fields if required
   - Use SSL connections in production
4. Session security:
   - Secure cookie flags in production
   - Configure appropriate session timeout
   - Invalidate sessions on logout

## Destructive operations

Prohibited without explicit approval:
- Deleting user accounts or critical data
- Bulk deletions
- Schema changes in production
- Disabling security features
- Modifying external service configuration
- Changing API credentials

Approval process:
1. Document operation purpose and impact
2. Test on staging environment
3. Create rollback plan
4. Get explicit approval
5. Schedule during maintenance window if applicable
6. Monitor closely after execution

## Incident response

Security incident procedure:
1. Isolate affected systems immediately
2. Document incident details (what, when, who, impact)
3. Notify stakeholders and affected users
4. Investigate root cause
5. Implement fix and verify effectiveness
6. Update security policies and documentation
7. Conduct post-mortem review

## Integration security

- Use dedicated client classes for external APIs
- Never inline credentials in application code
- Implement retry logic with exponential backoff
- Log all external API requests and responses (excluding sensitive data)
