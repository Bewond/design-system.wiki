<p align="center">
<img src="https://github.com/Bewond/design-system/blob/master/docs/assets/BDS/BDS-Color.png" width="100%" alt="BDS" />
</p>

## Color
Maintaining consistent and engaging digital interfaces, whether applications or experiences, demands extended guidance around color usage. The following concepts are the foundation as we strive to achieve balance and harmony through our User Interface design.

## Implementing color
BDS uses tokens and themes to manage color. Tokens are role-based, and themes specify the color values that serve those roles.

### Tokens
Tokens are a method of abstracting color by role or usage, independent of the actual color values. For a different theme, that same token could be mapped to a different hex value. Thus, tokens not only allow for more efficient color updates within a theme, but also enable easily switch between different themes.

A single token can be associated with multiple roles, but only if the color value is used consistently across those roles. This allows for uniform color application across themes while maintaining full styling flexibility.

### Themes
There are two default themes. The light theme use White and Gray 10 backgrounds, and the dark theme use Gray 100 and Gray 90 backgrounds. Default color tokens are provided for each component based on the primary background color.

## Tokens by theme
### White

| Token | Role | Value |
|--------------------|----------------------------------------------------------------------------|--------------------------------|
| `ui-background` | Default page background | **White**<br>—<br>#ffffff |
| `interactive-01` | Primary interactive color;<br>Primary buttons | **Blue 60**<br>—<br>#0f62fe |
| `interactive-02` | Secondary interactive color;<br>Secondary button | **Gray 80**<br>—<br>#393939 |
| `interactive-03` | 4.5:1 AA contrast;<br>Tertiary button | **Blue 60**<br>—<br>#0f62fe |
| `interactive-04` | 3:1 AA contrast;<br>Selected elements;<br>Active elements;<br>Accent icons | **Blue 60**<br>—<br>#0f62fe |
| `danger`| Danger button background;<br>3:1 AA contrast | **Red 60**<br>—<br>#da1e28 |
| `ui-01` | Container background on $ui-background;<br>Secondary page background | **Gray 10**<br>—<br>#f4f4f4 |
| `ui-02` | Container background on $ui-01;<br>`Light` variant background | **White**<br>—<br>#ffffff |
| `ui-03` | Subtle border;<br>Tertiary background | **Gray 20**<br>—<br>#e0e0e0 |
| `ui-04` | 3:1 aa element contrast;<br>Medium contrast border | **Gray 50**<br>—<br>#8d8d8d |
| `ui-05` | 4.5:1 aa element contrast;<br>High contrast border;Emphasis elements | **Gray 100**<br>—<br>#161616 |
| `decorative-01` | “Light” variant elements | **Gray 20**<br>—<br>#e0e0e0 |
| `text-01` | Primary text;<br>Body copy;<br>Headers;<br>Hover text color for $text-02 | **Gray 100**<br>—<br>#161616 |
| `text-02` | Secondary text;<br>Input labels | **Gray 70**<br>—<br>#525252 |
| `text-03` | Placeholder text | **Gray 40**<br>—<br>#a8a8a8 |
| `text-error` | Error message text | **Red 60**<br>—<br>#da1e28 |
| `icon-01` | Primary icons | **Gray 100**<br>—<br>#161616 |
| `icon-02` | Secondary icons | **Gray 70**<br>—<br>#525252 |
| `field-01` | Default input fields;Fields on $ui-backgrounds | **Gray 10**<br>—<br>#f4f4f4 |
| `inverse-01` | Inverse text color;Inverse icon color | **White**<br>—<br>#ffffff |
| `inverse-02` | High contrast backgrounds;High contrast elements | **Gray 80**<br>—<br>#393939 |
| `support-01` | Error | **Red 60**<br>—<br>#da1e28 |
| `support-02` | Success | **Green 50**<br>—<br>#24a148 |
| `support-03` | Warning | **Yellow**<br>—<br>#f1c21b |
| `inverse-support-01` | Danger in high contrast moments | **Red 50**<br>—<br>#fa4d56 |
| `inverse-support-02` | Success in high contrast moments | **Green 40**<br>—<br>#42be65 |
| `inverse-support-03` | Warning in high contrast moments | **Yellow**<br>—<br>#f1c21b |
| `overlay-01` | Background overlay | **Gray 100**<br>—<br>#161616 @ 50% |
