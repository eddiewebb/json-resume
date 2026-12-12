{
    "title":"Simple Little Toneout Generator",
    "link":"/tones",
    "image":"/img/twotone.png",
    "description":"Generate two tone toneouts commonly used by Fire/EMS. Useful for training and curiosity.",
    "tags":["javascript","jQuery","Firefighter", "toneout"],
    "featured":true,
    "weight":"150"
    
}

### Context
I was programming my Motorola Minitor V Pager and was looking at the various two-tone rules configured.  ANd while I know my [Fire toneout](https://wiki.radioreference.com/index.php/Fire_Tone_Out#:~:text=Fire%2DTone%20Out%20Operation%20allows,and%20long%20group%20tone%20paging.) by ear, I couldn't correlate to the Hz values used by the pager.  I google for a simple tone generator and found a few, but they were all single tone.  Whipped this up in an hour or so.

### Problems

1. Needed to hear the sound of multiple tone-out values to confirm which was Fire, EMS, and All County, but all pager had was the Hz value, and no means to play samples.
2. I wanted to decode existing tones and know their frequency.

### Solution
Some javascript and use of the [tone.js](https://tonejs.github.io/) library to collect inputs for the two tones, and play them back in the right cadence.  The table allows multiple rows to be added, with optional labels.  A table can also be saved by generating a shareable URL to prefill on next visit.  Files can be downloaded and uploaded to detect existing tones as well.
- Add Rows
- Play & Download Tones
- Generate shareable URL
- Upload or listen to decode new tones into values

#### Peru Pager Toneouts
Here's a [link to listen to the toneouts that my local Fire/EMS department uses](https://webbinaro.dev/tones/?1=Peru+Fire+%26+EMS%2C601.1%2C788.2&2=County+All+Call%2C1251.9%2C510.5&3=ADK+Tech+Rescue%2C746.8%2C879&4=Keeseville+Fire+%26+EMS%2C600.9%2C634.5&5=Morrisonville+Fire%2C600.9%2C707.3&6=South+Plattsburgh+Fire%2C634.5%2C669.9&7=Ausable+Forks+FIre%2C634.5%2C788.5&8=Saranac+Fire+%26+EMS%2C634.5%2C600.9) on our pagers as an example.

![Super Simple Toneout Generator](/img/twotone.png)
