## Overview
Modded event windows are available and can be used by passing this in your event:
```
gui_window = <event_window_key>
```
Any needed scopes are called using:
```
left_icon = <saved_scope>
center_icon = <saved_scope>
right_icon = <saved_scope>
```

## Available Event Windows

Character Windows:
- [event_window_1char_adventure](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_1char_adventure.png)
- [event_window_2char_adventure](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_2char_adventure.png)
- [event_window_2char_duel](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_2char_duel.png)
- [event_window_highlander](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_highlander.png)
- [event_window_3char_selection](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_3char_selection.png)

Superevent Windows:
- [event_window_superevent_newspaper](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_newspaper.png)
- [event_window_superevent_newspaper_full](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_newspaper_full.png)
- [event_window_superevent_classic](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_classic.png)
- [event_window_superevent_classic_full](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_classic_full.png)
- [event_window_superevent_modern](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_modern.png)
- [event_window_superevent_modern_full](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_modern_full.png)
- [event_window_superevent_crisis](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_superevent_crisis.png)

Widescreen Windows:
- [event_window_widescreen_classic](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_widescreen_classic.png)
- [event_window_widescreen_newspaper](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_widescreen_newspaper.png)

Ethics Style Window:
- [event_window_ethics](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_ethics.png)


Paper Style Window:
- [com_event_window_letter_simple](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/com_event_window_letter_simple.png)
- [com_event_window_letter_image](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/com_event_window_letter_image.png)
- [com_event_window_letter_paper](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/com_event_window_letter_paper.png) (Default View)
- [com_event_window_letter_paper](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/com_event_window_letter_paper_transcribed.png) (Transcribed View)
- [com_event_window_telegram](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/com_event_window_telegram.png)
- [com_event_window_newspaper](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/com_event_window_newspaper.png)

Europa Universalis V Style Windows:
- [event_window_europa_classic](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_europa_variants.png)
- [event_window_europa_1_char](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_europa_variants.png)
- [event_window_europa_2_char](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/event_windows/event_window_europa_variants.png)

Event Window Fix for Image Proportions Distortion
- [event_window_com_fixed_image_size] (docs/event_windows/event_window_com_fixed_image_size.png)

## Usage Notes
- For ease of use, any modded windows with characters will expect a character scope for the arguments `left_icon = scope:some_character`, `right_icon = scope:some_character` and `center_icon = scope:some_character` if the event has three characters. Just like the vanilla events do.
- `event_window_duel` also has an optional progress bar that will display below the flavor text
  - This is activated by setting the variable com_event_window_2char_duel_var
  - The progress bar will pull the value from this variable; it has a maximum of 100 and a minimum of 0
- `event_window_crisis` uses six character scopes saved as variables; documentation is provided in the `eventwindow.gui` file

### Newspaper Events
The Newspaper event allows overwriting of the header texts.
There are three optional localization keys that can be defined to overwrite the following values:
- `event_name.1.sub_title` - Newspaper name (default: Western Mail)
- `event_name.1.sub_left` - Topbar left text (default: No. 512)
- `event_name.1.sub_right` - Topbar right text (default: ONE PENNY)
- `event_name.1.sub_middle` - Topbar middle text (default: The current game date)

For the newspaper image,
the recommended minimum size is 440x292px,
or a multiple of that to keep the aspect ratio correct.

### Ethic Events
- Ethic events can have up to 9 buttons
- This is the order they are created in:
  - Center Button (Required)
  - Top & Bottom
  - Left & Right
  - Bottom Right & Top Left
  - Bottom Left & Top Right
- The Buttons do not support classical text but are optimized for texticons (i.e. `@innovation!`)