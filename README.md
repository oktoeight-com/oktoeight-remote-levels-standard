# The Oktoeight Remote Levels Standard

The Oktoeight Remote Levels Standard classifies how an industrial operation is monitored, supported, and controlled from outside the field location. It defines five levels from fully local operation to unattended remote operation.

The standard classifies an operating mode, not an entire product or facility. One system can operate at different levels under different conditions.

## Use this standard when

Use this standard when you need to:

- classify an industrial operating mode by remote control authority;
- define the field presence and fallback required for that mode;
- distinguish remote monitoring, remote support, remote control, and unattended operation; or
- record a classification that another person can review and reproduce.

Do not use this standard as a substitute for a safety lifecycle, risk assessment, cybersecurity requirements, or an automation taxonomy. Those properties and controls must be assessed separately.

## The five levels

| Level | Name | Control authority | Field presence | Required fallback |
| --- | --- | --- | --- | --- |
| **0** | Local operation | A field operator controls the equipment locally. | Required by the local operating mode | The field operator or local control system brings the equipment to a safe state. |
| **1** | Remote monitoring | A remote user has viewer-only process visibility and no process-response responsibility. A field operator retains control. | Required by the local operating mode | The local system and field operator remain unaffected by loss of the remote link. |
| **2** | Remote support | An assigned remote specialist analyzes, advises, or escalates process notifications without remote process, configuration, alarm, or software changes. A field operator authorizes and executes process actions. | Required by the local operating mode | The field operator continues locally without remote support. |
| **3** | Remote control | A remote operator controls the process, or is assigned to supervise it and intervene remotely. Local personnel are available and able to override, intervene, or perform physical work during the operating mode. | Defined presence, continuous or intermittent, during the operating mode | Local personnel take control, or the local control system reaches a defined safe state. |
| **4** | Unattended remote operation | A remote operator controls or supervises the process without relying on personnel at the equipment. | None required during the defined operating mode | The local control system reaches and maintains a defined safe state without the remote link or a field action. |

## Classification rules

Assign the highest level for which every mandatory condition is supported by evidence. A higher level includes the lower-level functions available in the same operating mode, but a capability that is not in use does not raise the classification.

1. Classify the function in use, not the maximum technical capability.
2. Identify who has control authority during normal operation.
3. Distinguish viewer-only monitoring from an assigned remote-support responsibility.
4. Identify whether field personnel must monitor, approve, override, or intervene.
5. Define what happens when communications, remote supervision, power, or a critical sensor fails.
6. Do not credit a remote connection as an independent protection layer. Safety instrumented functions and risk-assessed failure responses must remain local and automatic unless the applicable risk assessment explicitly permits another action.
7. Classify each materially different mode separately.
8. State every missing requirement that prevents a higher classification.
9. Record automation separately.

If a requirement for a higher level is missing, use the lower level only when that lower level's complete definition is met. If no level is fully met, return an unclassified result. If evidence is missing, return a provisional result only when the missing evidence is clearly named and the result is bounded by the available facts.

A remote write to the process, configuration, alarms, or software is a remote control action. This includes acknowledging an alarm in the control system and a single setpoint change. A remote user who is assigned and approved to make such writes in the operating mode is a remote operator in the Level 3 and Level 4 definitions. Classify the mode at Level 3 or Level 4 when the rest of that level's definition is met. Otherwise, or when the writes are not approved, return an unclassified result. Acknowledging a notification in a separate monitoring tool is not a remote write. A remote user who only confirms receipt can be at Level 1. A remote user who must respond to it, by assessing, advising, or escalating, has an assigned remote-support responsibility, so the mode is Level 2 when the rest of the Level 2 definition is met.

When the rest of the level definition is met, a remote dashboard alone is Level 1, and assigned remote advice with local execution is Level 2. A remote desktop connection is Level 3 only when the remote operator has approved control authority and the rest of the Level 3 definition is met. Level 4 requires no field action and a local safe-state response independent of the remote link.

## Boundary example

A remote operator can start, stop, and adjust an industrial process. Local personnel are available and able to take control if the remote link fails. This is **Level 3: Remote control**. If no field person is required and the local control system reaches and maintains the safe state without the remote link or field action, the same operating concept is **Level 4: Unattended remote operation**.

## Automation is a separate property

Remote operation and automation are related but different. Remote describes where the responsible human works and how authority crosses distance. Automation describes which tasks the system performs without continuous human input.

A highly automated system can operate locally at Level 0. A manually controlled system can operate remotely at Level 3 or Level 4. Record automation separately instead of treating it as the highest remote level.

## Minimum classification record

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

## Relationship to existing guidance

This standard adapts the clarity of established level taxonomies without copying their domain-specific levels. Related guidance, by publisher:

- [SAE International](https://www.sae.org): J3016 levels of driving automation, for road vehicles.
- [IMO](https://www.imo.org): the MASS Code, with modes of operation, remote operations centres, and fallback states, for ships.
- [DNV](https://www.dnv.com): AROS class notations for autonomous and remotely operated ships.
- [IOGP](https://www.iogp.org): Report 627, architectures for remote control, engineering, maintenance, and monitoring of industrial control systems in oil and gas.
- [IEC](https://www.iec.ch): IEC 62443 for industrial cybersecurity, whose security levels do not classify remote operation, and IEC 61511 for safety instrumented systems.
- [Idaho National Laboratory](https://inl.gov): Report INL/RPT-25-06057, proposed classes of remote operation for nuclear reactors.

Each of these covers one industry or one property. The gap is a compact, location-neutral classification across industries that separates monitoring, support, remote control, and unattended operation while naming control authority, field presence, and fallback behavior.

## Origin

The model generalizes operational evidence from industrial remote monitoring and remote operation. It separates viewer-only monitoring and assigned remote support from remote control, then distinguishes remote control with available field personnel from unattended remote operation.

## Agent skill

This repository is also a portable [Agent Skill](https://agentskills.io). To install it, copy or clone this repository into the skills directory used by an Agent Skills-compatible client. Keep the directory name `oktoeight-remote-levels-standard` so it matches the skill name in `SKILL.md`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a change.

## License

The Remote Levels Standard is available under the [MIT License](LICENSE).
