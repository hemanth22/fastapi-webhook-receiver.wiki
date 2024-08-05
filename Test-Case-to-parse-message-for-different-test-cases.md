Code:

```python
import json
with open('new_data.json','r') as file:
    data = json.load(file)
    #print(data)
    #source = data["source"]
    source = data.get("source", "Unknown source")
    #message = data["message"]
    message = data.get("message", "No message")
    #incident_detected = data["incident"]["detector"]["display_name"]
    incident = data.get("incident", {})
    detector = incident.get("detector", None)

    # Check if detector is None or an empty dictionary
    if detector and isinstance(detector, dict):
        display_name = detector.get("display_name", "Policy Break")
    else:
        display_name = "Policy Break"


    if display_name != "Policy Break":
        CommandCenterResponse = f"A message from Command Center, {message} and type of secret leak is {display_name} reported by {source}"
    else:
        CommandCenterResponse = f"A message from Command Center, {message} and {display_name} detected, reported by {source}"

    #print(incident_detected)
    #CommandCenterResponse = f"A message from Command Center, {message}, and type of secret leak is {incident_detected} reported by {source}"
    print(CommandCenterResponse)
```

```json
{
    "source": "GitGuardian",
    "timestamp": "2024-08-05T16:46:20.255960Z",
    "action": "incident_reopened",
    "message": "This incident has been reopened.",
    "target_user": "Hemanth B <hemanth22hemu@gmail.com>",
    "incident": {
        "id": 5505127,
        "date": "2023-01-16T14:40:06.079644Z",
        "detector": null,
        "secret_hash": null,
        "hmsl_hash": null,
        "secret_revoked": null,
        "validity": null,
        "occurrence_count": 3,
        "status": "triggered",
        "regression": false,
        "assignee_email": null,
        "severity": "info",
        "ignored_at": null,
        "ignore_reason": null,
        "resolved_at": null,
        "gitguardian_url": "https://dashboard.gitguardian.com/workspace/6741/incidents/5505127",
        "share_url": null
    }
}
```

```json
{
    "source": "GitGuardian",
    "timestamp": "2024-08-05T16:44:33.202057Z",
    "action": "incident_reopened",
    "message": "This incident has been reopened.",
    "target_user": "Hemanth B <hemanth22hemu@gmail.com>",
    "incident": {
        "id": 4545078,
        "date": "2020-08-11T17:08:12.000000Z",
        "detector": {
            "name": "username_password",
            "display_name": "Username Password",
            "nature": "generic",
            "family": "Other",
            "detector_group_name": "username_password",
            "detector_group_display_name": "Username Password"
        },
        "secret_hash": "Zfan+Npzvp73HLfRM7wiiEDkOuBBUFa1NRE/pflrzpa0RzGYP4G6lsSULyTx/pbN",
        "hmsl_hash": "d5e00b7739802dda3ab0e0d195f6ea8b383574d4a903b45558310c05b0a6f42f",
        "secret_revoked": false,
        "validity": "no_checker",
        "occurrence_count": 1,
        "status": "triggered",
        "regression": false,
        "assignee_email": null,
        "severity": "info",
        "ignored_at": null,
        "ignore_reason": null,
        "resolved_at": null,
        "gitguardian_url": "https://dashboard.gitguardian.com/workspace/6741/incidents/4545078",
        "share_url": null
    }
}
```