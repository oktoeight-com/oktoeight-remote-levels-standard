---
name: oktoeight-remote-levels-standard
description: Classify an industrial operating mode from Level 0 (local operation) to Level 4 (unattended remote operation) with the Oktoeight Remote Levels Standard. Use when classifying or reviewing remote monitoring, remote support, remote control, or unattended operation by control authority, field presence, and fallback behavior.
---

# Oktoeight Remote Levels Standard

Classify an industrial operating mode by remote control authority, field presence, and fallback behavior. Do not classify an entire product or facility. The same system can have different levels in different modes.

## Invocation and scope

Use this standard when a user asks to classify or review an industrial operating mode involving remote monitoring, support, control, or unattended operation.

Do not use it as a substitute for a safety lifecycle, risk assessment, cybersecurity requirements, or an automation taxonomy. Assess those properties separately.

## Levels

| Level | Name | Control authority | Field presence | Required fallback |
| --- | --- | --- | --- | --- |
| 0 | Local operation | A field operator controls the equipment locally. | Required by the local operating mode | The field operator or local control system brings the equipment to a safe state. |
| 1 | Remote monitoring | A remote user has viewer-only process visibility and no process-response responsibility. A field operator retains control. | Required by the local operating mode | The local system and field operator remain unaffected by loss of the remote link. |
| 2 | Remote support | An assigned remote specialist analyzes, advises, or escalates process notifications without remote process, configuration, alarm, or software changes. A field operator authorizes and executes process actions. | Required by the local operating mode | The field operator continues locally without remote support. |
| 3 | Remote control | A remote operator controls the process, or is assigned to supervise it and intervene remotely. Local personnel are available and able to override, intervene, or perform physical work during the operating mode. | Defined presence, continuous or intermittent, during the operating mode | Local personnel take control, or the local control system reaches a defined safe state. |
| 4 | Unattended remote operation | A remote operator controls or supervises the process without relying on personnel at the equipment. | None required during the defined operating mode | The local control system reaches and maintains a defined safe state without the remote link or a field action. |

## Required inputs

Obtain these facts:

- the system or function and operating mode;
- the remote role and field role;
- who has control authority;
- required field presence;
- the communications path;
- the defined safe state;
- responses to loss of communications, supervision, power, and critical sensors;
- the automation in use;
- evidence for each claim; and
- known limitations.

Do not infer a capability from installed technology alone. Classify the function that is in use.

## Procedure

1. Confirm the scope and operating mode. Classify each materially different mode separately.
2. Identify who has control authority during normal operation.
3. Distinguish viewer-only monitoring from an assigned remote-support responsibility.
4. Identify every action required from field personnel.
5. Identify the fallback owner and the response to each required communications, supervision, power, and critical-sensor failure.
6. Compare the evidence with the five level definitions.
7. Assign the highest level for which every mandatory condition is supported by evidence. A higher level includes the lower-level functions available in the same operating mode, but a capability that is not in use does not raise the classification.
8. State every missing requirement that prevents a higher classification.
9. Record automation separately.

If a requirement for a higher level is missing, use the lower level only when that lower level's complete definition is met. If no level is fully met, return an unclassified result. If evidence is missing, return a provisional result only when the missing evidence is clearly named and the result is bounded by the available facts.

A remote write to the process, configuration, alarms, or software is a remote control action. This includes acknowledging an alarm in the control system and a single setpoint change. A remote user who is assigned and approved to make such writes in the operating mode is a remote operator in the Level 3 and Level 4 definitions. Classify the mode at Level 3 or Level 4 when the rest of that level's definition is met. Otherwise, or when the writes are not approved, return an unclassified result. Acknowledging a notification in a separate monitoring tool is not a remote write. A remote user who only confirms receipt can be at Level 1. A remote user who must respond to it, by assessing, advising, or escalating, has an assigned remote-support responsibility, so the mode is Level 2 when the rest of the Level 2 definition is met.

When the rest of the level definition is met, a remote dashboard alone is Level 1, and assigned remote advice with local execution is Level 2. A remote desktop connection is Level 3 only when the remote operator has approved control authority and the rest of the Level 3 definition is met. Level 4 requires no field action and a local safe-state response independent of the remote link.

Do not credit a remote connection as an independent protection layer. Safety instrumented functions and risk-assessed failure responses must remain local and automatic unless the applicable risk assessment explicitly permits another action.

## Boundary example

A remote operator can start, stop, and adjust an industrial process. Local personnel are available and able to take control if the remote link fails. This is **Level 3: Remote control**. If no field person is required and the local control system reaches and maintains the safe state without the remote link or field action, the same operating concept is **Level 4: Unattended remote operation**.

## Automation

Remote operation and automation are separate properties.

Remote operation identifies where the responsible human works and how control authority crosses distance. Automation identifies which tasks the system performs without continuous human input.

Do not increase a remote level because a system is automated. Do not decrease a remote level because a remote operator controls the system manually.

## Output

Return one classification record:

```text
System or function:
Operating mode:
Remote level: [0-4 and name, or unclassified; mark a provisional result]
Remote role:
Field role:
Control authority:
Field presence:
Communications path:
Safe state:
Loss-of-communications response:
Loss-of-supervision response:
Loss-of-power response:
Critical-sensor-failure response:
Automation:
Evidence:
Limitations:
Requirements for next level:
```

Do not claim certification or compliance with another standard.
