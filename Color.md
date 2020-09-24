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