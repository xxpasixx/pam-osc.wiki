You could add your own Device configuration or adjust the current ones.
Just create a new yourDeviceName.json in the mappings folder.

# Control:
Used by Faders / Rotary Encoders.

```
control: {
        midiID: 'executorID',
        1: '201',
}
```

it expects Values from 0-127

# Note:
Used by Buttons.
## Executor Buttons
Can also assinged to xKeys: 191-198, 291-298

```
"note": {
        "midiID": {
            "exec": ExecuterID as Numer
        },
        "1": {
            "exec": 402
        },
}
```

## Commands
Commands can be use to trigger thinks like HIGHLIGHT, SOLO, BLIND, Previous Page, Next Page, etc.

```
        "40": {
            "cmd": "HIGHLIGHT",
            "minValue": 100
        },
```

For these CMD's there is a LED Button Feedback:
- HIGHLIGHT
- LOWLIGHT
- SOLO
- BLIND

minValue is responsible, that the command is only send once on each button press. And not again on the release.

## QuickKeys
Quick Keys can be Used to trigger the original function in MA. For example when you want to add more to the command or don't want to execute it directls.

! You have to create the QuickKeys inside of MA.

Fore Example: STORE, AT, etc.

```
        "104": {
            "quicKey": "ESC",
            "minValue": 100
        },
```

minValue is responsible, that the command is only send once on each button press. And not again on the release.

## local (only for Encoder Wheels)
with local you can change the behavior of the encoer wheels.

With attribute you can change the Attribute of the current encoder.
```
"84": {
    "local": "attribute",
    "attribute": "dimmer"
},
```

With `encoderFine `or `encoderRough` you can divide by 10 or multiply by 10 all encoders.
```
        "48": {
            "local": "encoderFine",
            "minValue": 100
        },
        "49": {
            "local": "encoderRough",
            "minValue": 100
        },
```

# buttonFeedbackMapper
Here you can mapp different LED Feedbacks. For the most cases you can leafe it with the default:

```
"buttonFeedbackMapper": "function(value) { if (value == 'On') { return 127;} if (value == 'Off'){ return 0;} return 0; }",
```

You can also add it to every note to give a specific feedback for a button:

```
    "0": {
      "exec": 301,
      "buttonFeedbackMapper": "function(value) { if (value == 'On') { return 3;} if (value == 'Off'){ return 0;} return 0; }"
    },
```

# Permannent Feedback

If you want to have a Button lighitning up all the time you can add `permanentFeedback`.

You can define the Midi value that will be send:

```
    "82": {
      "quicKey": "ESC",
      "minValue": 100,
      "permanentFeedback": 127
    },
```

# rltvControl
## For normal Executors
If you have a rotary Encoder, that sends relative values, you can still assign them to a normal Executor fader.


exec: The executor

currentValue: Must be there, but just leave it 0

posFrom: the Positve start Value

posTo: the Positive max Value

negFrom: the Negative start Value

negTo: the Negative max Value

returnChannel: some have a different Channel for the LED ring. if not, just give it the same MidiID

returnFrom: if the LED ring has a special range for different LED Styles (Normal, pan, etc.) it can be defined here

returnTo: the values will be maped to this range

```
        "16": {
            "exec": 401,
            "currValue": 0,
            "posFrom": 1,
            "posTo": 8,
            "negFrom": 65,
            "negTo": 72,
            "returnChannel": 48,
            "returnFrom": 32,
            "returnTo": 43
        },
```

## Atribute / Encoders
Yes, you can controll Encoders over a Relative Rotary Encoder.

the PosFrom/To and negFrom/To behave the same as for the executors.

### attribute
Can be any MA Attribute Hardcoded.
Examples:
- Dimmer
- Pan
- Tilt
- ColorRGB_R
- ColorRGB_G
- ColorRGB_B
- ColorRGB_W

if you assign the atribute "current", you can use other Buttons on your device to controll what attribute you would like to controll.

if you click the first button, you controll the dimmer, by clicking the second one, you controll the pan:

Check out [Note - local](https://github.com/xxpasixx/pam-osc/wiki/create-module#local-only-for-encoder-wheels)

The default one for current is Dimmer.
```
        "60": {
            "attribute": "current",
            "posFrom": 1,
            "posTo": 1,
            "negFrom": 65,
            "negTo": 65,
            "amount": 1.0
        }
```

# Display
This is specific, for the xTouch with the LCD displays.

The colors are mapped automaticaly.

```
"display": {
        "display Index 0-7": executor ID as Number
        "0": 201,
}
```