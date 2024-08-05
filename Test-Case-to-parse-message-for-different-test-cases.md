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