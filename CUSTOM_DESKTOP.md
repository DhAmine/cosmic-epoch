# Custom COSMIC desktop

This branch starts at COSMIC Epoch 1.12.0 and pins five component forks.
The pins preserve the revisions used to develop the customizations. Some
component patches were originally built against earlier revisions.

| Component | Customizations |
| --- | --- |
| cosmic-comp | Dock dodge while dragging a floating window |
| cosmic-app-library | Saved drag-and-drop order and cleanup of stale launchers |
| cosmic-applets | Workspace pill, clipboard history, system monitor, per-app volume, notification center, and compact power controls |
| cosmic-notifications | Rounded pop-up cards, animated entry and exit, stacking, and seven-second default timeout |
| cosmic-files | Search, sorting, filtering, and bulk rename |

Clone the pinned sources with:

```sh
git clone --branch custom-desktop --recurse-submodules https://github.com/DhAmine/cosmic-epoch.git
```

See the upstream README for build prerequisites and the Epoch build commands.

## Desktop preferences

The optional [preset](presets/cosmic/) contains COSMIC config keys for the
top panel, bottom dock, dark theme builder, and window clipping. Back up your
COSMIC settings before applying these values under `~/.config/cosmic/`.
Apply the preset with the applets installed, and sign out and back in so the
session reloads the layout. The theme builder settings serve as values for
recreating the dark theme. COSMIC Settings can regenerate the derived theme.

The preset excludes personal data, app and clipboard history, wallpapers,
launcher order, and audio session state. The Launcher and Player use their
upstream sources. The locally installed standalone dock app-list build is
not represented by a separate source patch in these forks.
