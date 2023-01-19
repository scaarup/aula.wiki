# Entities card with additional information
Example:

![image](https://user-images.githubusercontent.com/8055470/213455423-51858229-6cc1-4a17-b645-b9696a43c6c9.png)

```yaml
type: entities
entities:
  - type: conditional
    conditions:
      - entity: input_boolean.morn_unger
        state: 'on'
    row:
      entity: sensor.hojelse_skole_emilie
      name: SFO Emilie
      type: custom:secondaryinfo-entity-row
      secondary_info: >-
        {% if state_attr("sensor.hojelse_skole_emilie", "ExitTime") |
        regex_search('^[0-9]') -%} 
            Gå-Hjem tid {{ state_attr('sensor.hojelse_skole_emilie', 'exitTime')
        }}<br> {%- endif %}


         {% if state_attr("sensor.hojelse_skole_emilie",
        "selfDeciderStartTime") | regex_search('^[0-9]') -%} Selvbestemmer fra
        {{ state_attr('sensor.hojelse_skole_emilie', 'selfDeciderStartTime') }}
        til {{ state_attr('sensor.hojelse_skole_emilie', 'selfDeciderEndTime')
        }} {%- endif %}
  - type: conditional
    conditions:
      - entity: input_boolean.morn_unger
        state: 'on'
    row:
      entity: sensor.hojelse_skole_rasmus
      name: SFO Rasmus
      type: custom:secondaryinfo-entity-row
      secondary_info: >-
        {% if state_attr("sensor.hojelse_skole_rasmus", "ExitTime") |
        regex_search('^[0-9]') -%} 
            Gå-Hjem tid {{ state_attr('sensor.hojelse_skole_rasmus', 'exitTime')
        }}<br> {%- endif %}


         {% if state_attr("sensor.hojelse_skole_rasmus",
        "selfDeciderStartTime") | regex_search('^[0-9]') -%} Selvbestemmer fra
        {{ state_attr('sensor.hojelse_skole_rasmus', 'selfDeciderStartTime') }}
        til {{ state_attr('sensor.hojelse_skole_rasmus', 'selfDeciderEndTime')
        }} {%- endif %}
header:
  type: picture
  image: local/aula.png
  tap_action:
    action: none
  hold_action:
    action: none
````

# Display ugeplaner/ugenoter

  ```yaml
  type: markdown
  content: '{{ state_attr("sensor.hojelse_skole_emilie", "ugeplan") }}'
  title: Ugeplan for Emilie
  ```

  Another example using vertical-stack and collapsable-cards:
  
  ![image](https://user-images.githubusercontent.com/8055470/200306258-1c9e98ff-75d9-4111-994c-a69833e40c61.png)

```yaml
type: vertical-stack
cards:
  - type: custom:collapsable-cards
    title: Ugeplan Emilie
    cards:
      - type: markdown
        content: '{{ state_attr("sensor.hojelse_skole_emilie", "ugeplan") }}'
  - type: custom:collapsable-cards
    title: Ugeplan Emilie, næste uge
    cards:
      - type: markdown
        content: '{{ state_attr("sensor.hojelse_skole_emilie", "ugeplan_next") }}'
  - type: custom:collapsable-cards
    title: Ugeplan Rasmus
    cards:
      - type: markdown
        content: '{{ state_attr("sensor.hojelse_skole_rasmus", "ugeplan") }}'
  - type: custom:collapsable-cards
    title: Ugeplan Rasmus, næste uge
    cards:
      - type: markdown
        content: '{{ state_attr("sensor.hojelse_skole_rasmus", "ugeplan_next") }}' 
```

# If there is a new/unread message in Aula, display it

![image](https://user-images.githubusercontent.com/8055470/213454252-c23c6dc3-39eb-4a23-a8a7-8e0f98fbba9d.png)


```yaml
type: conditional
conditions:
  - entity: binary_sensor.aula_aulamessage
    state: 'on'
card:
  type: markdown
  content: |-
    ## {{ state_attr('binary_sensor.aula_aulamessage', 'subject') }}
    ### Fra: {{ state_attr('binary_sensor.aula_aulamessage', 'sender') }}

    {{ state_attr('binary_sensor.aula_aulamessage', 'text') }}
```