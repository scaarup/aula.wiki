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