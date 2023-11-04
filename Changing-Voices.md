In order to change the voice of the bot, you will need to edit the following parameters in main_usercontext.py.

For a list of supported voices, go here: [supported voices](https://cloud.google.com/text-to-speech/docs/voices)
    
  ```python
    voice = texttospeech.VoiceSelectionParams(
        language_code="en-GB",
        name= "en-GB-Wavenet-B",
        ssml_gender=texttospeech.SsmlVoiceGender.MALE,
    )
   ```