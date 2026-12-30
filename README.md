# FiveM Weapon Maker

Turn `.ydr` and `.ytd` model files into a ready-to-use add-on weapon resource for FiveM.

**Free to use. Not open source.** Your files stay on your PC.

![Turning the weapon, hiding attachments and moving them in the 3D preview](https://raw.githubusercontent.com/Trko0045/WeaponMaker/main/docs/preview.gif)

**[Download](https://github.com/Trko0045/WeaponMaker/releases/latest)** · **[Report a bug](https://github.com/Trko0045/WeaponMaker/issues/new?template=bug_report.yml)** · **[Request a feature](https://github.com/Trko0045/WeaponMaker/issues/new?template=feature_request.yml)**

## Features

- **Complete resource:** weapon metas, `fxmanifest.lua` and the in-game name
- **3D preview:** see your weapon with its attachments on it
- **Placement editor:** move and rotate attachments, with undo and redo
- **ox_inventory ready:** each download includes the entries for your weapons and attachments
- **Import:** open an existing weapon resource `.zip`
- **Windows app:** automatic updates and a genuine check for downloads

## Download

Get it from [Releases](https://github.com/Trko0045/WeaponMaker/releases/latest):

| File                               | For                                        |
| ---------------------------------- | ------------------------------------------ |
| `WeaponMaker-Setup-x.x.x.exe`      | Installed app, updates itself (recommended) |
| `WeaponMaker-x.x.x-portable.exe`   | Runs without installing, no auto update    |
| `WeaponMaker.html`                 | Runs in your browser                       |

Only download it from this page. To check a file, open the Windows app and choose **Check a downloaded file**.

## Quick start

1. Drop in your `.ydr` and `.ytd` files. Check which file is the weapon body and which are attachments.
2. Set the name, spawn name and **Based on** type. Pick the closest type: it decides animations, sound and reload.
3. Adjust the attachments in the 3D preview.
4. Download the resource and unzip it into your server's `resources` folder.
5. Add `ensure your_resource_name` to `server.cfg` and restart the server.

### ox_inventory

Copy the entries from the `README.txt` in your download into `ox_inventory/data/weapons.lua`, then restart the server. Players need the matching ammo item, for example `ammo-rifle`.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| Weapon will not reload | Check the ammo item and the **Based on** type. Compare with a standard GTA weapon of the same type. |
| Old version still shows in game | Replace the whole folder, restart the server and rejoin. |
| No 3D preview | Turn on hardware acceleration. The rest of the tool still works without it. |

## Good to know

- You can move attach points your model already has, but not add new ones.
- Standard GTA attachments are not drawn in the preview.
- Only use and share models you have the rights to.

## Feedback

Use the [issue forms](https://github.com/Trko0045/WeaponMaker/issues/new/choose). Do not attach models or files you are not allowed to share, and remove keys and IP addresses from logs.

## License

© 2026 cmdrGreen. Free to use, not open source: no selling, re-uploading or reusing the code without permission. See [LICENSE](https://github.com/Trko0045/WeaponMaker/blob/main/LICENSE).

FiveM Weapon Maker is not affiliated with or endorsed by Rockstar Games or Cfx.re.
