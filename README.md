# Attention Workspaces

An [Omarchy](https://omarchy.org) bar widget: Omarchy's own workspace numbers, with a pulse on any workspace whose window asks for attention. A coding agent waiting for input or a terminal bell on another workspace makes that workspace's number pulse until you go there.

<img src="screenshots/bar.gif" alt="Workspace numbers on the bar, with workspace 3 pulsing red">

Everything else is the built-in Workspaces widget, unchanged: each monitor's bar shows that monitor's workspaces numbered 1–10, the workspace on screen carries its layout icon (click it to cycle the layout), and scrolling over the numbers switches workspaces. If you'd rather have a fuller replacement with named workspaces, previews and reordering, see [Beautiful Workspace Bar](https://github.com/brandonpollack23/omarchy-beautiful-workspace-bar), which also pulses urgent workspaces.

## Requirements

- Omarchy with the Hyprland desktop and its stock per-monitor workspace numbering.
- An app that asks Hyprland for attention, which sets the window's "urgent" flag. Many terminals can do this when they ring the bell while unfocused; check your terminal's bell settings.

## Install

```bash
omarchy plugin add https://github.com/tkabalin/omarchy-attention-workspaces --enable
```

It takes the place of the built-in Workspaces widget, so remove that one from the bar. Update with `omarchy plugin update`.

## Usage

Nothing to set up. When a window on another workspace asks for attention, that workspace's number pulses in your theme's urgent colour until you go there. Click a number to switch to that workspace, click the current workspace's layout icon to cycle its layout, and scroll over the numbers to move between workspaces.

## Remove

```bash
omarchy plugin remove tkabalin.attention-workspaces
```

This deletes the plugin's folder. The widget has no settings and writes no files. Put the built-in Workspaces widget back on the bar afterwards.

## Limitations

- A window that asks for attention on the workspace you're looking at doesn't pulse, because you can already see it.
- The widget is a copy of Omarchy's built-in Workspaces widget, so changes Omarchy makes to that widget only arrive here when this plugin is updated.

## How it works

Hyprland sets a workspace's `urgent` flag when one of its windows asks for attention, and clears it once you focus that workspace. The widget fades that workspace's number in and out while the flag is set.

Like the built-in widget, it reads each monitor's block of workspace numbers from `~/.local/state/omarchy/monitors/workspaces`. Omarchy's layout commands (Super + L) only tell the built-in widget to refresh its layout icon, so this widget refreshes when `~/.local/state/omarchy/workspace-layout-notification` changes instead, which those commands write after every layout change. Both are Omarchy's internal files, not a documented interface, so an Omarchy update may break the widget.
