# OutRoad gp

Race five rivals over three laps of Cinder Gorge, a 5.4 km industrial canyon circuit with a vertical loop, a 360° tunnel and a jump over open air. Pick one of six vehicles and test its weapon in the garage.

## Play offline

Download [index.html](./index.html) with GitHub’s **Download raw file** button and open it in a desktop browser with WebGL 2. The game includes Three.js, the fonts and their licenses. Sound effects use Web Audio.

| Action | Keys |
| --- | --- |
| Select racer or steer | A / D or Left / Right |
| Start race | Enter |
| Fire or test weapon | Space |
| Left or right airbrake | Q / E |
| Brake | S or Down |
| Boost | Shift |
| Pause or resume | Esc or P |
| Restart | R |
| Return to garage from pause or results | G |
| Toggle audio | M |
| Toggle fullscreen | F |

Throttle is automatic. Cyan pads recharge shields and add speed. Shoot the red cores on saws and crushers to disable them briefly.

## Edit and build

The playable HTML contains the readable game code under **GAME SOURCE**. To work with separate files, download and extract [OutRoad-gp-source.zip](./OutRoad-gp-source.zip). Open the extracted `outroad-gp` folder, edit the files in `src` and run `node build.cjs` to regenerate `index.html`. The archive includes the libraries, fonts and licenses. No package installation is needed.

## Static hosting

Serve `index.html` from the site root. The committed file is ready to deploy as a static page without a build command.
