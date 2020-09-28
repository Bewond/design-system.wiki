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
In some cases, it is helpful to apply light components to dark backgrounds or dark components to light backgrounds. This technique is useful to focus attention or create visual tension.

### White
#### Core color tokens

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

#### Interactive color tokens
| Token | Role | Value |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| `focus` | Focus border;<br>Focus underline | **Blue 60**<br>—<br>#0f62fe |
| `inverse-focus-ui` | Focus on high contrast moments | **White**<br>—<br>#ffffff |
| `hover-primary` | $interactive-01 hover | **Blue 60 hover**<br>—<br>#0353e9 |
| `hover-primary-text` | $interactive-01 text hover | **Blue 70**<br>—<br>#054ada |
| `hover-secondary` | $interactive-02 hover | **Gray 80 hover**<br>—<br>#4c4c4c |
| `hover-ui` | $ui-01 hover;<br>$ui-02 hover;<br>Transparent background hover | **Gray 10 hover**<br>—<br>#e5e5e5 |
| `hover-ui-light` | “Light” variant hover | **Gray 10 hover**<br>—<br>#e5e5e5 |
| `hover-selected-ui` | Selected row hover | **Gray 20 hover**<br>—<br>#cacaca |
| `inverse-hover-ui` | Hover for $inverse-02 | **Gray 80 hover**<br>—<br>#4c4c4c |
| `active-primary` | $interactive-01 active | **Blue 80**<br>—<br>#002d9c |
| `active-secondary` | $interactive-02 active;<br>$inverse-01 active | **Gray 60**<br>—<br>#6f6f6f |
| `active-ui` | $ui-01 active;<br>$ui-02 active | **Gray 30**<br>—<br>#c6c6c6 |
| `selected-ui` | Selected UI elements | **Gray 20**<br>—<br>#e0e0e0 |
| `skeleton-01` | Skeleton state of graphics | **Gray 10 hover**<br>—<br>#e5e5e5 |
| `skeleton-02` | Skeleton state of texts | **Gray 30**<br>—<br>#c6c6c6 |
| `disabled-01` | Disabled fields;<br>Disabled backgrounds;<br>Disabled border | **Gray 10**<br>—<br>#f4f4f4 |
| `disabled-02` | Disabled elements on $disabled-01;<br>Disabled label;<br>Disabled text on $disabled-01;<br>Disabled icons;<br>Disabled border | **Gray 30**<br>—<br>#c6c6c6 |

### Gray 100
#### Core color tokens

| Token | Role | Value |
|--------------------|----------------------------------------------------------------------------|--------------------------------|
| `ui-background` | Default page background | **Gray 100**<br>—<br>#161616 |
| `interactive-01` | Primary interactive color;<br>Primary buttons | **Blue 60**<br>—<br>#0f62fe |
| `interactive-02` | Secondary interactive color;<br>Secondary button | **Gray 60**<br>—<br>#6f6f6f |
| `interactive-03` | 4.5:1 AA contrast;<br>Tertiary button | **White**<br>—<br>#ffffff |
| `interactive-04` | 3:1 AA contrast;<br>Selected elements;<br>Active elements;<br>Accent icons | **Blue 50**<br>—<br>#4589ff |
| `danger` | Danger button background;<br>3:1 AA contrast | **Red 60**<br>—<br>#da1e28 |
| `ui-01` | Container background on $ui-background;<br>Secondary page background | **Gray 90**<br>—<br>#262626 |
| `ui-02` | Container background on $ui-01;<br>`Light` variant background | **Gray 80**<br>—<br>#393939 |
| `ui-03` | Subtle border;<br>Tertiary background | **Gray 80**<br>—<br>#393939 |
| `ui-04` | 3:1 aa element contrast;<br>Medium contrast border | **Gray 60**<br>—<br>#6f6f6f |
| `ui-05` | 4.5:1 aa element contrast;<br>High contrast border;Emphasis elements | **Gray 10**<br>—<br>#f4f4f4 |
| `decorative-01` | “Light” variant elements | Gray 70<br>—<br>#525252 |
| `text-01` | Primary text;<br>Body copy;<br>Headers;<br>Hover text color for $text-02 | **Gray 10**<br>—<br>#f4f4f4 |
| `text-02` | Secondary text;<br>Input labels | **Gray 30**<br>—<br>#c6c6c6 |
| `text-03` | Placeholder text | **Gray 60**<br>—<br>#6f6f6f |
| `text-error` | Error message text | **Red 40**<br>—<br>#ff8389 |
| `icon-01` | Primary icons | **Gray 10**<br>—<br>#f4f4f4 |
| `icon-02` | Secondary icons | **Gray 30**<br>—<br>#c6c6c6 |
| `field-01` | Default input fields;Fields on $ui-backgrounds | **Gray 90**<br>—<br>#262626 |
| `inverse-01` | Inverse text color;Inverse icon color | **Gray 100**<br>—<br>#161616 |
| `inverse-02` | High contrast backgrounds;High contrast elements | **Gray 10**<br>—<br>#f4f4f4 |
| `support-01` | Error | **Red 50**<br>—<br>#fa4d56 |
| `support-02` | Success | **Green 40**<br>—<br>#42be65 |
| `support-03` | Warning | **Yellow**<br>—<br>#f1c21b |
| `inverse-support-01` | Danger in high contrast moments | **Red 60**<br>—<br>#da1e28 |
| `inverse-support-02` | Success in high contrast moments | **Green 50**<br>—<br>#24a148 |
| `inverse-support-03` | Warning in high contrast moments | **Yellow**<br>—<br>#f1c21b |
| `overlay-01` | Background overlay | **Gray 100**<br>—<br>#161616 @ 70% |

#### Interactive color tokens

| Token | Role | Value |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| `focus` | Focus border;<br>Focus underline | **White**<br>—<br>#ffffff |
| `inverse-focus-ui` | Focus on high contrast moments | **Blue 60**<br>—<br>#0f62fe |
| `hover-primary` | $interactive-01 hover | **Blue 60 hover**<br>—<br>#0353e9 |
| `hover-primary-text` | $interactive-01 text hover | **Blue 30**<br>—<br>#a6c8ff |
| `hover-secondary` | $interactive-02 hover | **Gray 60 hover**<br>—<br>#606060 |
| `hover-ui` | $ui-01 hover;<br>$ui-02 hover;<br>Transparent background hover | **Gray 90 hover**<br>—<br>#353535 |
| `hover-ui-light` | “Light” variant hover | **Gray 70**<br>—<br>#525252 |
| `hover-selected-ui` | Selected row hover | **Gray 80 hover**<br>—<br>#4c4c4c |
| `inverse-hover-ui` | Hover for $inverse-02 | **Gray 10 hover**<br>—<br>#e5e5e5 |
| `active-primary` | $interactive-01 active | **Blue 80**<br>—<br>#002d9c |
| `active-secondary` | $interactive-02 active;<br>$inverse-01 active | **Gray 80**<br>—<br>#393939 |
| `active-ui` | $ui-01 active;<br>$ui-02 active | **Gray 70**<br>—<br>#525252 |
| `selected-ui` | Selected UI elements | **Gray 80**<br>—<br>#393939 |
| `skeleton-01` | Skeleton state of graphics | **Gray 80 hover**<br>—<br>#353535 |
| `skeleton-02` | Skeleton state of texts | **Gray 80**<br>—<br>#393939 |
| `disabled-01` | Disabled fields;<br>Disabled backgrounds;<br>Disabled border | **Gray 90**<br>—<br>#262626 |
| `disabled-02` | Disabled elements on $disabled-01;<br>Disabled label;<br>Disabled text on $disabled-01;<br>Disabled icons;<br>Disabled border | **Gray 70**<br>—<br>#525252 |
