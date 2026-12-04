# Epicor Kinetic Administration: Troubleshooting Queued Reports

A service desk runbook for an Epicor Kinetic administrator investigating a report that a user submitted but never received. The worked example uses fictional data.

## Start with one task

Ask for the report name, submission time and time zone, company, environment, output choice and task ID if available. Before resubmitting, check the original task in System Monitor with an account authorized to view it. Record its status and any available task log. Repeated submissions can produce duplicate output.

| What you observe | What to check next |
|---|---|
| No matching task | Verify the environment, user, submission time and monitor filters. Ask the user to show how they submitted the report. |
| Task stays queued | Check whether it was scheduled for later. Compare it with another task on the same agent submitted around the same time. If several due tasks are waiting, investigate the agent or escalate to the hosting team. |
| Task starts and fails | Read the first relevant error in the task log. Check whether the failure follows one report style, parameter set or company. Reproduce with sample records in a test environment. |
| Task completes but the user sees nothing | Check the requested output destination. Test preview separately from printing or email to narrow the issue to rendering or delivery. |

## Worked example: a purchase order preview stays queued

In a fictional test environment, a buyer submits a purchase order preview at 09:05. At 09:15 the task is still queued. A second report due on the same agent is also waiting. The administrator checks the schedule and confirms both tasks should already have run. This points the investigation toward shared task processing.

For a self-managed installation, the authorized service owner checks agent status, environment assignment and logs. For a hosted installation where the administrator lacks service access, send the task IDs, timestamps and affected environment to the hosting support team. Record the cause only after it is confirmed.

## Verify recovery

1. Check whether the original queued tasks resumed before submitting a fresh test.
2. Confirm that the buyer can open the original preview and that it shows the expected purchase order and company.
3. Check that other due tasks on the same agent are progressing.
4. Record the confirmed cause, action taken, verification time and user confirmation in the incident ticket.

## Example handover note

“Two due reports in TEST remained queued on the same agent. Both task IDs and submission times were supplied to the service owner. After processing resumed, the buyer opened the expected purchase order preview. The second report also completed.”

Adapt the checks to your Kinetic release, hosting arrangement and permissions. This is a portfolio simulation.
