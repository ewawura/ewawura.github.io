# Recovery Steps Knowledge Transfer Document
**System:** [Financial Processing System Name]  
**Last Updated:** [Date]  
**Document Owner:** [Your Name]

---

## 1. System Overview & Architecture

### Components
- **Message Queues (MQ):** [Brief description, purpose]
- **Kafka:** [Topics, purpose, criticality]
- **Java Microservices:** [List key services and their functions]
- **React JS UI:** [User-facing applications]
- **Financial Gateway:** [Integration points]
- **API Gateway:** [Entry points]
- **Infrastructure:** VMs and OpenShift containers

### Critical Dependencies
- [Service A] depends on [Service B]
- [List critical integration points]
- [External systems we depend on]

---

## 2. Detection & Initial Assessment

### How Issues Are Detected
- **Monitoring Alerts:** [Tool names: Splunk, Prometheus, etc.]
- **User Reports:** [Helpdesk ticket system]
- **Automated Health Checks:** [URLs or tools]
- **Financial Reconciliation Alerts:** [Daily/hourly checks]

### Initial Triage Steps (First 5 Minutes)
1. **Assess Impact**
   - How many users affected?
   - Are transactions processing?
   - Is data at risk?
   - What's the financial exposure?

2. **Check System Status Dashboard**
   - URL: [Dashboard link]
   - Key metrics to check: [CPU, memory, queue depths, error rates]

3. **Immediate Notifications**
   - Severity 1 (System Down): Notify [Team Lead, Manager, On-Call]
   - Severity 2 (Degraded): Notify [Team Lead]
   - Severity 3 (Minor): Log and investigate

### Escalation Contacts
| Role | Name | Phone | Email | When to Escalate |
|------|------|-------|-------|------------------|
| Team Lead | [Name] | [Number] | [Email] | All Sev 1 issues |
| Manager | [Name] | [Number] | [Email] | Sev 1 > 30 mins |
| Infrastructure Team | [Name] | [Number] | [Email] | VM/network issues |
| DBA Team | [Name] | [Number] | [Email] | Database issues |
| Security Team | [Name] | [Number] | [Email] | Suspected breach |

---

## 3. Diagnosis Process

### Log Locations & Access

#### MQ Logs
- **Location:** [File path or logging tool]
- **Access:** [SSH command or UI link]
- **Key fields:** Correlation ID, Message ID, Queue Name, Error Code
- **Common commands:**
  ```bash
  # View recent errors
  [command]
  
  # Check queue depth
  [command]
  ```

#### Kafka Logs
- **Location:** [Path]
- **Access:** [Command]
- **Key fields:** Topic, Partition, Offset, Consumer Group
- **Common commands:**
  ```bash
  # Check consumer lag
  [command]
  
  # View topic details
  [command]
  ```

#### Java Microservices Logs
- **Location:** [Splunk query or file path]
- **Access:** [URL or SSH]
- **Key fields:** Request ID, Service Name, Timestamp, Log Level
- **How to increase log level:**
  ```bash
  # For service [X]
  [command or API call]
  
  # Remember to revert after debugging
  ```

#### React UI Logs
- **Browser Console:** F12 Developer Tools
- **Server Logs:** [Location]
- **Common issues:** API call failures, authentication errors

#### Gateway Logs
- **Financial Gateway:** [Location and access]
- **API Gateway:** [Location and access]
- **Key metrics:** Response times, error rates, throughput

### Correlation & Tracing
- **Correlation ID format:** [Example: TXN-20240312-123456]
- **How to trace a transaction:**
  1. Get correlation ID from [source]
  2. Search in [system 1]
  3. Follow to [system 2]
  4. Check final state in [system 3]

### Health Check Commands
```bash
# Check OpenShift pod status
[command]

# Check VM health
[command]

# Database connectivity
[command]

# External system connectivity
[command]
```

---

## 4. Recovery Actions by Component

### MQ Recovery

#### Restart MQ Manager
```bash
# Stop
[command]

# Start
[command]

# Verify
[command]
```

#### Queue Management
- **Check queue depth:** [command]
- **Drain stuck queue:** [steps]
- **Message replay:** [procedure]
- **Dead letter queue handling:** [steps]

#### Common MQ Issues
| Issue | Symptoms | Recovery Steps |
|-------|----------|----------------|
| Queue Full | Messages backing up, timeouts | 1. Check consumer status<br>2. Increase queue depth if safe<br>3. Start additional consumers |
| Connection Lost | Connection errors in logs | 1. Check network<br>2. Restart MQ manager<br>3. Restart consuming services |
| Poison Message | Consumer stuck on one message | 1. Identify message<br>2. Move to dead letter queue<br>3. Restart consumer |

### Kafka Recovery

#### Reset Consumer Group
```bash
# View current offset
[command]

# Reset to specific offset
[command]

# Reset to timestamp
[command]
```

#### Partition Rebalancing
- When needed: [scenarios]
- How to trigger: [command]
- What to monitor: [metrics]

#### Common Kafka Issues
| Issue | Symptoms | Recovery Steps |
|-------|----------|----------------|
| Consumer Lag | Lag increasing, processing delays | 1. Check consumer health<br>2. Scale consumers if needed<br>3. Investigate slow processing |
| Broker Down | Partition unavailable errors | 1. Check broker status<br>2. Coordinate with infrastructure<br>3. Verify replication |
| Rebalance Storm | Constant rebalancing | 1. Check consumer timeouts<br>2. Review processing times<br>3. Adjust configuration |

### Java Microservices Recovery

#### Restart Service (OpenShift)
```bash
# Check current status
oc get pods -n [namespace]

# Delete pod (triggers restart)
oc delete pod [pod-name] -n [namespace]

# Watch restart
oc get pods -n [namespace] -w

# Check logs
oc logs [pod-name] -n [namespace] --tail=100
```

#### Restart Service (VM)
```bash
# Stop service
[command]

# Verify stopped
[command]

# Start service
[command]

# Verify running
[command]
```

#### Rollback Deployment
```bash
# OpenShift rollback
oc rollout undo dc/[deployment-config] -n [namespace]

# Verify rollback
oc rollout status dc/[deployment-config] -n [namespace]
```

#### Service Restart Order (IMPORTANT)
When multiple services need restart, follow this order:
1. [Service A - reason]
2. [Service B - reason]
3. [Service C - reason]

#### Common Service Issues
| Issue | Symptoms | Recovery Steps |
|-------|----------|----------------|
| Out of Memory | OOM errors, pod crashes | 1. Check heap dump if available<br>2. Restart pod<br>3. Monitor memory usage<br>4. Escalate if repeats |
| Database Connection Pool Exhausted | Timeout errors, slow responses | 1. Check DB connection count<br>2. Restart service<br>3. Review query performance |
| Circuit Breaker Open | Calls failing to downstream service | 1. Check downstream service health<br>2. Verify network connectivity<br>3. Wait for auto-recovery or manually reset |

### React UI Recovery

#### Clear Cache & Redeploy
```bash
# Clear CDN cache
[command or process]

# Rollback deployment
[command]

# Force browser cache clear
# Instruct users: Ctrl+Shift+R (or Cmd+Shift+R on Mac)
```

#### Common UI Issues
| Issue | Symptoms | Recovery Steps |
|-------|----------|----------------|
| Stale JavaScript | Features not working, old UI | 1. Clear CDN cache<br>2. Update version number<br>3. Notify users to hard refresh |
| API Call Failures | Blank screens, error messages | 1. Check API gateway<br>2. Verify authentication service<br>3. Check CORS configuration |

### Gateway Recovery

#### Financial Gateway Restart
```bash
# Stop gateway
[command]

# Start gateway
[command]

# Verify connections
[command]
```

#### API Gateway Restart
```bash
# Restart process
[command]

# Check rate limits
[command]

# Verify routes
[command]
```

#### Common Gateway Issues
| Issue | Symptoms | Recovery Steps |
|-------|----------|----------------|
| Rate Limit Hit | 429 errors | 1. Check which client hitting limit<br>2. Adjust if legitimate<br>3. Block if attack |
| SSL Certificate Expired | TLS handshake failures | 1. Emergency: Use fallback cert<br>2. Coordinate cert renewal<br>3. Update configuration |
| Routing Misconfiguration | 404 errors, wrong service | 1. Check routing table<br>2. Compare with last known good<br>3. Revert configuration |

---

## 5. Data Integrity & Financial Validation

### Critical: Before Declaring Recovery Complete

#### Transaction Reconciliation
1. **Count Check**
   - Expected transactions: [how to calculate]
   - Actual processed: [where to check]
   - Command: [SQL query or tool]

2. **Balance Validation**
   - Run balance check: [procedure]
   - Verify against: [reference system]
   - Acceptable variance: [threshold]

3. **Duplicate Detection**
   - Check for duplicate transaction IDs: [query]
   - Idempotency key validation: [process]

4. **Missing Transaction Detection**
   - Query: [SQL or search]
   - Compare against: [source system]

### Data Integrity Checks
```sql
-- Check for transactions in last hour
[SQL query]

-- Verify no duplicates
[SQL query]

-- Check for orphaned records
[SQL query]
```

### When to Involve Other Teams
- **Compliance Team:** If any transactions were lost or duplicated
- **Audit Team:** For issues lasting > 1 hour or affecting > £X
- **Finance Team:** For reconciliation discrepancies > [threshold]
- **Legal Team:** For potential regulatory breach

### Regulatory Reporting
- If issue affected transactions for > [time period], must report to [regulator]
- Form to complete: [form name/link]
- Deadline: [timeframe]
- Contact: [person/team]

---

## 6. Post-Recovery Validation

### System Health Verification Checklist
- [ ] All services showing healthy in monitoring dashboard
- [ ] Queue depths back to normal levels
- [ ] Error rates below threshold ([X]%)
- [ ] Response times within SLA ([X]ms)
- [ ] All scheduled jobs completed successfully
- [ ] End-to-end test transaction processed successfully
- [ ] No alerts firing

### End-to-End Test
```bash
# Run smoke test
[command or procedure]

# Expected result
[describe success criteria]
```

### Monitoring Period
- Monitor closely for: [X hours] after recovery
- Watch for: [specific metrics]
- Set up alerts for: [conditions]

### Customer Communication
- **If customer-facing impact:** Notify [customer support team]
- **Template:** [link to communication template]
- **Approval needed from:** [manager/team lead]

---

## 7. Common Scenarios & Playbooks

### Scenario 1: MQ Queue Backing Up
**Symptoms:** Queue depth increasing, transaction delays, timeout alerts

**Root Causes:**
- Consumer service down
- Slow processing due to downstream issues
- Message format errors

**Recovery Steps:**
1. Check consumer service health: `[command]`
2. If consumer down, restart: `[command]`
3. If consumer healthy, check processing rate: `[query]`
4. Check downstream dependencies: `[list services to check]`
5. If message format issue, move bad messages to DLQ: `[procedure]`
6. Scale consumers if needed: `[command]`
7. Monitor queue depth until back to normal: `[normal range]`

**Validation:**
- Queue depth: < [X] messages
- Processing rate: > [Y] msgs/sec
- No errors in consumer logs

---

### Scenario 2: Microservice Memory Issues
**Symptoms:** OOM errors, pod restarts, slow response times

**Root Causes:**
- Memory leak
- Increased load
- Inefficient queries

**Recovery Steps:**
1. Immediate: Restart affected pod: `oc delete pod [pod-name]`
2. Check heap dump if available: `[location]`
3. Review recent code changes for memory issues
4. Check current load vs. normal: `[monitoring dashboard]`
5. If load is high, scale horizontally: `oc scale --replicas=[X]`
6. Monitor memory usage: `[dashboard link]`
7. If issue persists, escalate to [team]

**Validation:**
- Memory usage: < [X]% of limit
- No OOM errors in logs
- Response times: < [Y]ms p95

---

### Scenario 3: Database Connection Issues
**Symptoms:** Connection timeout errors, "max connections reached"

**Root Causes:**
- Connection leak
- Traffic spike
- Database performance issues

**Recovery Steps:**
1. Check current connections: `[SQL query]`
2. Identify services holding connections: `[query]`
3. Kill long-running queries if safe: `[DBA approval needed]`
4. Restart services with connection leaks: `[service list]`
5. Verify connection pool configuration: `[config location]`
6. If traffic spike, scale services: `[command]`
7. Coordinate with DBA if database issue suspected

**Validation:**
- Active connections: < [X]
- No connection timeout errors
- Query response times normal

---

### Scenario 4: Kafka Consumer Lag
**Symptoms:** Increasing lag, delayed processing, stale data

**Root Causes:**
- Consumer slower than producer
- Consumer restarts
- Processing errors

**Recovery Steps:**
1. Check lag: `kafka-consumer-groups --describe --group [group-name]`
2. Identify slow partitions: `[command]`
3. Check consumer logs for errors: `[location]`
4. If consumer healthy but slow:
   - Scale consumers: `[command]`
   - Check processing logic for inefficiencies
5. If specific partition lagging, check for:
   - Large messages: `[query]`
   - Processing errors: `[logs]`
6. Consider temporary offset skip if safe: `[approval process]`

**Validation:**
- Lag: < [X] messages per partition
- All consumers processing
- No errors in logs

---

### Scenario 5: API Gateway Timeout
**Symptoms:** 504 Gateway Timeout errors, slow API responses

**Root Causes:**
- Upstream service slow/down
- Network issues
- Gateway resource exhaustion

**Recovery Steps:**
1. Check upstream service health: `[dashboard]`
2. Test direct connection to upstream: `curl [endpoint]`
3. Check gateway resource usage: `[command]`
4. Review gateway logs: `[location]`
5. Check network latency: `[monitoring tool]`
6. If gateway issue, restart: `[command]`
7. If upstream slow, escalate to service owner
8. Consider circuit breaker if needed: `[config change]`

**Validation:**
- API response times: < [X]ms p95
- No timeout errors
- Upstream services healthy

---

## 8. Rollback Procedures

### When to Rollback vs. Fix Forward

**Rollback When:**
- Issue caused by recent deployment
- Fix will take > [X minutes]
- Data integrity at risk
- Simple rollback available

**Fix Forward When:**
- Issue not related to deployment
- Quick fix available
- Rollback would cause data loss
- Rollback not possible (schema changes)

### Rollback Decision Matrix
| Time Since Deploy | Severity | Action |
|-------------------|----------|--------|
| < 1 hour | Sev 1 | Rollback immediately |
| < 1 hour | Sev 2 | Attempt quick fix (15 min), else rollback |
| > 4 hours | Any | Investigate, likely fix forward |

### OpenShift Rollback
```bash
# View deployment history
oc rollout history dc/[deployment-config]

# Rollback to previous
oc rollout undo dc/[deployment-config]

# Rollback to specific version
oc rollout undo dc/[deployment-config] --to-revision=[X]

# Monitor rollback
oc rollout status dc/[deployment-config]
```

### VM Deployment Rollback
```bash
# Stop current version
[command]

# Switch to previous version
[command]

# Start previous version
[command]

# Verify
[command]
```

### Database Schema Rollback
**WARNING:** Requires DBA approval and coordination

1. Assess if rollback is safe (no data loss)
2. Coordinate with DBA team
3. Execute migration rollback: `[command]`
4. Verify data integrity: `[queries]`

---

## 9. Incident Documentation

### Required Documentation
After every incident, document in [ticketing system]:

1. **Incident Summary**
   - Start time, end time, duration
   - Services affected
   - User impact

2. **Root Cause**
   - What caused the issue
   - Why existing monitoring didn't catch it earlier

3. **Recovery Actions Taken**
   - Step-by-step what was done
   - Who did what and when

4. **Data Impact**
   - Transactions affected
   - Any data loss or corruption
   - Reconciliation results

5. **Lessons Learned**
   - What went well
   - What could be improved
   - Action items

### Post-Incident Review (PIR)
For Severity 1 incidents:
- Schedule PIR within [X] days
- Attendees: [list roles]
- Create action items for prevention
- Update runbooks and documentation

---

## 10. Preventive Maintenance

### Regular Health Checks
- **Daily:** Check queue depths, error rates, disk space
- **Weekly:** Review performance trends, check for degradation
- **Monthly:** Review and update this document, test recovery procedures

### Monitoring to Set Up (If Not Already)
- [ ] Queue depth alerts (MQ, Kafka)
- [ ] Memory usage alerts per service
- [ ] Database connection pool monitoring
- [ ] API response time degradation
- [ ] Failed transaction alerts
- [ ] Disk space alerts
- [ ] Certificate expiration alerts

### Testing Recovery Procedures
- Quarterly: Test recovery procedures in non-prod
- Annually: Chaos engineering exercises
- After major changes: Verify all procedures still valid

---

## 11. Quick Reference

### Emergency Contacts
| Team | Phone | Slack Channel |
|------|-------|---------------|
| On-Call Engineer | [Number] | #on-call |
| Team Lead | [Number] | #team-leads |
| Infrastructure | [Number] | #infrastructure |
| DBA | [Number] | #database-team |
| Security | [Number] | #security-team |

### Key URLs & Access
- **Monitoring Dashboard:** [URL]
- **Log Aggregation:** [URL]
- **OpenShift Console:** [URL]
- **Ticketing System:** [URL]
- **Runbook Repository:** [URL]

### Common Commands Cheat Sheet
```bash
# Check OpenShift pod health
oc get pods -n [namespace]

# View pod logs
oc logs [pod-name] -n [namespace] --tail=100 -f

# Restart pod
oc delete pod [pod-name] -n [namespace]

# Scale deployment
oc scale --replicas=[X] dc/[deployment-config]

# Check Kafka lag
kafka-consumer-groups --describe --group [group-name]

# MQ queue depth
[command]

# Database connections
[SQL query]
```

---

## Document Change Log
| Date | Author | Changes |
|------|--------|---------|
| [Date] | [Name] | Initial creation |
| | | |

---

## Appendix

### A. System Architecture Diagram
[Insert or link to diagram]

### B. Network Diagram
[Insert or link to diagram]

### C. Data Flow Diagram
[Insert or link to diagram]

### D. Glossary
- **DLQ:** Dead Letter Queue
- **Sev 1:** Severity 1 - System down, customer impact
- **Sev 2:** Severity 2 - Degraded performance
- **PIR:** Post-Incident Review
- **OOM:** Out of Memory

### E. Useful Scripts
[Link to repository of automation scripts]

### F. Training Resources
- Kafka training: [link]
- OpenShift training: [link]
- Financial systems compliance: [link]