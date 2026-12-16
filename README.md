# Q-SYS HTML5 Showcase

A touch panel interface for a Q-SYS meeting room, built with Angular and shown at the Q-SYS UK Dev Summit 2024. It runs in a web browser and talks directly to a Q-SYS Core using the official [`@q-sys/qrwc`](https://www.npmjs.com/package/@q-sys/qrwc) library.

Use it as a working demo, or as a starting point for your own Q-SYS web interface. The matching Q-SYS Designer file is included.

## Preview

![Lighting page with the room controls menu open](docs/images/menu.png)

| Camera | Graphic EQ |
| --- | --- |
| ![Camera page with preview, presets and privacy controls](docs/images/camera.png) | ![Graphic EQ page with response curve and band sliders](docs/images/graphic-eq.png) |
| **Parametric EQ** | **Responsalyzer** |
| ![Parametric EQ page with seven adjustable bands](docs/images/parametric-eq.png) | ![Responsalyzer page with live measurement graph](docs/images/responsalyzer.png) |

*Screenshots use simulated values. With a camera connected, the Camera page shows its preview image instead of "Offline".*

## What it controls

- **Camera:** pan, tilt, zoom, presets, auto framing and privacy
- **Lighting:** four levels and four presets
- **Audio:** program volume and mute, graphic EQ, parametric EQ and Responsalyzer
- **Displays:** video playback
- **Climate & Shades:** an animated window blind

## Getting started

### You will need

- [Node.js](https://nodejs.org/) 22.22.3 or later in the 22.x series, 24.15 or later in the 24.x series, or 26 and above
- [Git](https://git-scm.com/)
- A Q-SYS Core that your computer can reach over the network
- Q-SYS Designer to load the design. The included file was saved in version 10.5.2

No Core to hand? You can still run the app and look around, but the controls won't respond.

### 1. Load the Q-SYS design

Open [`Dev Summit 2024.qsys`](<q-sys _design_files/Dev Summit 2024.qsys>) in Q-SYS Designer, change the Core to match yours, then save it to the Core and run it.

### 2. Download the project

```bash
git clone https://github.com/ColinHasted/Q-SYS-UK-Dev-Summit-2024_HTML5-Showcase.git
cd Q-SYS-UK-Dev-Summit-2024_HTML5-Showcase
npm ci
```

### 3. Add your Core's details

Make a copy of `src/environments/environment.example.ts` named `environment.ts` in the same folder:

```bash
cp src/environments/environment.example.ts src/environments/environment.ts
```

Then edit `environment.ts`:

```ts
export const environment = {
  qsys: {
    host: '192.168.1.100', // your Core's IP address or hostname
    apiKey: '',            // QRC access key, or empty if access control is off
  },
};
```

The app won't build without this file. Git ignores it, so your details won't be committed.

### 4. Start the app

```bash
npm start
```

Open <http://localhost:4200>. Tap the menu button at the bottom left to move between pages.

## Connection options

Add these to the address to change settings without editing any files:

| Option | Example | What it does |
| --- | --- | --- |
| `host` | `?host=192.168.1.50` | Connects to a different Core |
| `poll` | `?poll=350` | Sets how often to check for updates, in milliseconds (default 200) |

Combine them with `&`, for example `http://localhost:4200/?host=192.168.1.50&poll=350`.

The access key is only ever sent to the host set in `environment.ts`, so `?host=` works for other Cores only if they have access control turned off.

## Hosting it

```bash
npm run build
```

This creates a static site in `dist/q-sys-teams-example/browser`, which you can copy to any web server.

> [!WARNING]
> Your access key is built into the site's JavaScript, so anyone who can open the app can read it. By default the connection to the Core is also unencrypted. Only host the app on a network you trust, and don't share the `dist` folder.

Serve the site over `http://`. Browsers block pages loaded over `https://` from using the default `ws://` connection. To use `https://`, install a certificate that your browsers trust on the Core and set `host` to `wss://your-core-hostname`.

## Using your own design

The app finds components by name, so your design needs the same component names as the included file. To use different names, change them in the page components under `src/app/teams/components`.

Each component must also be accessible to external control: set its **Code Access** property to **External** or **All** in Q-SYS Designer.

To connect a new control, use `bindControl` inside an Angular component:

```ts
private readonly qrwc = inject(QrwcAngularService);

readonly mute = this.qrwc.bindControl('ProgramVolume', 'mute', false);

toggleMute() {
  this.mute.setValue(!this.mute());
}
```

`mute()` is an Angular signal, so the page updates whenever the value changes on the Core.

### Where things are

| Folder | Contents |
| --- | --- |
| `src/app/teams` | The main screen and its pages |
| `src/qrwc` | The connection to the Core, plus wrappers for common Q-SYS components |
| `src/environments` | Your Core's address and access key |
| `q-sys _design_files` | The Q-SYS Designer file |

## Troubleshooting

**The build says it can't find `environments/environment`.**
You haven't created `environment.ts` yet. See [step 3](#3-add-your-cores-details).

**The app loads but nothing responds.**
Open the browser console (F12) and look for messages starting with `QRWC`. Check that the Core's address and access key are right, that the design is running, and that your computer can reach the Core.

**Only some controls work.**
Check that the component's name matches the one in the app and that its Code Access is set to External or All.

## License

Released under the [MIT License](LICENSE). Q-SYS names and logos belong to their respective owners.
