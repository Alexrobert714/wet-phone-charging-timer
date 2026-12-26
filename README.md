# Wet phone charging timer

One small web page for the moment a phone says "liquid detected". It counts how long the port has been drying, tells you when it is reasonable to try the charger again, and lists what not to push into the port.

Open `index.html`. The start time is kept in the browser, so you can close the page and come back. It works offline and sends nothing.

## Timings

| Time | Message |
|---|---|
| Under 30 minutes | Keep waiting |
| 30 minutes to 24 hours | Try the charger, and wait longer if the warning returns |
| Over 24 hours | Try another cable, then get help |

These come from [Apple's support page for iPhone](https://support.apple.com/en-us/102643). They are not a guarantee that a port is dry. To follow another maker's advice, change the two numbers in `message()`.

## Related

For what to do in the first few minutes after a drop in water, see [how to remove water from a phone](https://waterejectorapp.com/how-to-remove-water-from-phone/) on Water Ejector App, a site I run.
