Welcome to the Buienalarm wiki!

Melding speaker TTS automation example

Use Edge TTS to speak out a rain message when expecting more then 1mm rain and when speakers are not playing anything
Use buienalarm or my_buienalarm as the trigger and the message to say.
It triggers by every change every 5 minutes and stops when there is no rain or less then 1mm expecting
Fill <je_plaats> with the sensor entity id you are using and "media_player.speakers" with the entity id of you speaker speaker

`alias: Melding buienalarm`
`description: "Melding verwachte duur regen op speaker via buienalarm"`
`triggers:`
  `- entity_id:`
      `- sensor.my_buienalarm_<je_plaats>`
    `for:`
      `hours: 0`
      `minutes: 0`
      `seconds: 0`
    `trigger: state`
`conditions:`
  `- condition: numeric_state`
    `entity_id: sensor.neerslag_verwacht_<je plaats>`
    `above: 1`
  `- condition: not`
    `conditions:`
      `- condition: state`
        `entity_id: media_player.kantoor`
        `state: playing`
      `- condition: state`
        `entity_id: media_player.speakers`
        `state: playing`
`actions:`
  `- data:`
      `entity_id:`
        `- media_player.speakers`
      `message: "{{ states(\"sensor.my_buienalarm_<je_plaats>\") }}"`
      `cache: true`
      `options:`
        `voice: nl-NL-MaartenNeural`
        `volume: +10%`
    `action: tts.say`
`mode: single`
