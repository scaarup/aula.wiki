## Example 1 - get notified so your kids remember their gymclothes

```yaml
alias: Husk idræt
description: ""
trigger:
  - platform: calendar
    event: start
    offset: "-15:0:0"
    entity_id: calendar.skoleskema_emilie
  - platform: calendar
    event: start
    offset: "-15:0:0"
    entity_id: calendar.skoleskema_rasmus
condition:
  - condition: template
    value_template: "{{ 'Idræt' in trigger.calendar_event.summary }}"
action:
  - service: notify.apps
    data:
      message: Husk idrætstøj til i morgen
      title: Idrætstøj
mode: single
```

The above example will look for the word "idræt" in a schoolschedule calendar summary, and notify.