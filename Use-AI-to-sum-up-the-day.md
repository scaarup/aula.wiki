Create an AI prompt which contains todays school schedule and the week plan, tell AI to sum up the day.

Example result:
          
          Hej Rasmus! 

          I dag har du følgende fag:

          - Dansk
          - Natur/teknologi
          - Matematik

          Du får fri efter den sidste lektion klokken 13:30.

          I din ugeplan står der, at du skal arbejde med:

          - **Natur/teknologi**: Du deltager i Kartondysten.
          - **Matematik**: Du arbejder videre i Multi med kapitlet "gange".

Script:
```yaml
alias: AI Ramus dag
sequence:
  - variables:
      calendar_summary: ""
  - action: calendar.get_events
    metadata: {}
    data:
      duration:
        hours: 10
        minutes: 0
        seconds: 0
      start_date_time: "{{ now().strftime('%Y-%m-%d') }} 07:00:00"
    target:
      entity_id: calendar.skoleskema_rasmus
    response_variable: calendar
  - variables:
      skoleskema: >-
        {% set events =
        calendar['calendar.skoleskema_rasmus']['events'] %}
        {% set target_timezone = 'Europe/Copenhagen' %} {% set today =
        now().strftime('%Y-%m-%d') %} {% for event in events %}
          {% set event_date = event.start[:10]   %} 
          {% if event_date == today %}
              {% set event_start = as_datetime(event.start) %}
              {% set event_end = as_datetime(event.end) %}
              {% set event_start_converted = event_start.astimezone(now().tzinfo) %}
              {% set event_end_converted = event_end.astimezone(now().tzinfo) %}
          - Summary: {{ event.summary.split(',') | first }}
            Start: {{ event_start_converted }}
            End: {{ event_end_converted }}
          {% endif %}
        {% endfor %}
  - action: conversation.process
    metadata: {}
    data:
      text: >
        Jeg hedder Rasmus og herunder er mit skoleskema for i dag og min
        ugeplan. Nævn hvilke fag jeg har i dag - uden tidspunkter. Nævn hvornår
        jeg har fri. Hvis ugenoterne indholder information om de fag jeg skal
        have i dag, beskriv hvad jeg skal arbejde med. Nævn kun fag fra
        ugenplanen som indgår i mit skoleskema for i dag. Start med en hilsen.
        Brug ingen forkortelser. Mit skoleskema: {{ skoleskema }} Min ugeplan:
        {{ state_attr("sensor.hojelse_skole_rasmus", "ugeplan") }}
      agent_id: conversation.chatgpt
    response_variable: summary_response
    enabled: true
  - action: tts.google_translate_say
    metadata: {}
    data:
      cache: false
      message: "{{ summary_response.response.speech.plain.speech }}"
      entity_id: media_player.sonos_move
      language: da
description: ""
```
