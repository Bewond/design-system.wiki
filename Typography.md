<p align="center">
<img src="https://github.com/Bewond/design-system/blob/master/docs/assets/BDS/BDS-Typography.png" width="100%" alt="BDS" />
</p>

## Typography
Typography can help create clear hierarchies, organize information, and guide users through a product or experience.

### Type tokens and sets
BDS uses type tokens and themes to manage typography. Type tokens are pre-set configurations of typographic elements such as font size, weight, or leading. Selecting the appropriate type style is determined by layout or template structure. Layouts may have several levels of architecture or areas that require varying typographic hierarchies.

### Productive and Expressive type sets
Productive type is reserved for use in product design, where the user needs to focus on tasks. The Productive styles are curated to create a series of clear user expectations about hierarchy. Expressive type, on the other hand, allows for a more dramatic, graphic use of type in editorial and marketing design — which many users would find distracting in product.

## Typeface: BDSans
BDS uses the open-source typeface BDSans (currently in development). It has been carefully designed to meet Bewond’s needs. BDSans can be accessed and downloaded from the GitHub Repo.

#### Sans-serif font stack
`font-family: 'BDSans', 'Helvetica Neue', Arial, sans-serif;`

## Other Typefaces
BDSans can be used in conjunction with other characters, [Roboto](https://fonts.google.com/specimen/Roboto) and [IBM Plex](https://fonts.google.com/specimen/IBM+Plex+Sans) are recommended.

## Basic typeset

### Supporting styles
<table>
  <tr>
    <th>Token</th>
    <th>Description</th>
    <th>Data</th>
  </tr>
  <tr>
    <td><code>code-01</code></td>
    <td>This is for inline code snippets and smaller code elements.</td>
    <td>
      <strong>Type: </strong>IBM Plex Mono<br>
      <strong>Size: </strong>12px / .75rem<br>
      <strong>Line-height: </strong>16px / 1em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>.32px<br>
    </td>
  </tr>
  <tr>
    <td><code>code-02</code></td>
    <td>This is for large code snippets and larger code elements.</td>
    <td>
      <strong>Type: </strong>IBM Plex Mono<br>
      <strong>Size: </strong>14px / .875rem<br>
      <strong>Line-height: </strong>20px / 1.25em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>.32px<br>
    </td>
  </tr>
  <tr>
    <td><code>label-01</code></td>
    <td>This is for field labels in components and error messages.</td>
    <td>
      <strong>Type: </strong>Roboto<br>
      <strong>Size: </strong>12px / .75rem<br>
      <strong>Line-height: </strong>16px / 1em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>.32px<br>
    </td>
  </tr>
  <tr>
    <td><code>helper-text-01</code></td>
    <td>This is for explanatory helper text that appears below<br> a field title within a component.</td>
    <td>
      <strong>Type: </strong>Roboto<br>
      <strong>Size: </strong>12px / .75rem<br>
      <strong>Line-height: </strong>16px / 1em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>.32px<br>
    </td>
  </tr>
</table>

### Body
<table>
  <tr>
    <th>Token</th>
    <th>Description</th>
    <th>Data</th>
  </tr>
  <tr>
    <td><code>body-short-01</code></td>
    <td>This is for short paragraphs with no more than four lines and<br> is commonly used in components.</td>
    <td>
      <strong>Type: </strong>Roboto<br>
      <strong>Size: </strong>14px / .875rem<br>
      <strong>Line-height: </strong>18px / 1.125em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>.16px<br>
    </td>
  </tr>
  <tr>
    <td><code>body-long-01</code></td>
    <td>This is commonly used in both the expressive and the<br> productive type theme layouts for long paragraphs<br>
      with
      more than four lines.<br> It is a good size for comfortable, long-form reading.<br> Use this for longer body copy
      in
      components<br> such as accordion or structured list.<br> Always left-align this type; never center it.</td>
    <td>
      <strong>Type: </strong>Roboto<br>
      <strong>Size: </strong>14px / .875rem<br>
      <strong>Line-height: </strong>20px / 1.25em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>.16px<br>
    </td>
  </tr>
  <tr>
    <td><code>body-short-02</code></td>
    <td>This is for short paragraphs with no more than four lines and<br> is commonly used in the expressive type theme
      for layouts.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>16px / 1rem<br>
      <strong>Line-height: </strong>22px / 1.375em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>body-long-02</code></td>
    <td>This is commonly used in the expressive type theme layouts<br> for long paragraphs with more than four
      lines.<br>
      The looser line height and larger size makes for comfortable,<br> long-form reading, in mediums that allow for
      more
      space.<br> This size type is rarely used for body copy in components.<br> Always left-align type; never center it.
    </td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>16px / 1rem<br>
      <strong>Line-height: </strong>24px / 1.5em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
</table>

## Productive typeset
Productive type is reserved for use in product design, where the user needs to focus on tasks.

### Headings
<table>
  <tr>
    <th>Token</th>
    <th>Description</th>
    <th>Data</th>
  </tr>
  <tr>
    <td><code>productive-heading-01</code></td>
    <td>This is for component and layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>14px / .875rem<br>
      <strong>Line-height: </strong>18px / 1.125em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>.16px<br>
    </td>
  </tr>
  <tr>
    <td><code>productive-heading-02</code></td>
    <td>This is for component and layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>16px / 1rem<br>
      <strong>Line-height: </strong>22px / 1.375em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>productive-heading-03</code></td>
    <td>This is for component and layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>20px / 1.25rem<br>
      <strong>Line-height: </strong>28px / 1.75em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>productive-heading-04</code></td>
    <td>This is for layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>28px / 1.75rem<br>
      <strong>Line-height: </strong>36px / 2.25em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>productive-heading-05</code></td>
    <td>This is for layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>32px / 2rem<br>
      <strong>Line-height: </strong>40px / 2.5em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>productive-heading-06</code></td>
    <td>This is for layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>42px / 2.625rem<br>
      <strong>Line-height: </strong>50px / 3.125em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>productive-heading-07</code></td>
    <td>This is for layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>54px / 3.375rem<br>
      <strong>Line-height: </strong>64px / 4em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
</table>

## Expressive type sets
Expressive type is reserved for use in editorial and digital marketing experiences which may require more dynamic typographic hierarchies and more variety in the Heading scale.

### Headings
<table>
  <tr>
    <th>Token</th>
    <th>Description</th>
    <th>Data</th>
  </tr>
  <tr>
    <td><code>expressive-heading-01</code></td>
    <td>This is for component and layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>14px / .875rem<br>
      <strong>Line-height: </strong>20px / 1.25em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>.16px<br>
    </td>
  </tr>
  <tr>
    <td><code>expressive-heading-02</code></td>
    <td>This is for component and layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>16px / 1rem<br>
      <strong>Line-height: </strong>24px / 1.5em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>expressive-heading-03</code></td>
    <td>This is for component and layout headings.</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>20px / 1.25rem<br>
      <strong>Line-height: </strong>28px / 1.75em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>expressive-heading-04</code></td>
    <td>Heading style</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>28px / 1.75rem<br>
      <strong>Line-height: </strong>36px / 2.25em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>expressive-heading-05</code></td>
    <td>Heading style</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>42px / 2.625rem<br>
      <strong>Line-height: </strong>50px / 3.125em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>expressive-heading-06</code></td>
    <td>Heading style</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>42px / 2.625rem<br>
      <strong>Line-height: </strong>50px / 3.125em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
</table>

### Paragraphs and quotes
<table>
  <tr>
    <th>Token</th>
    <th>Description</th>
    <th>Data</th>
  </tr>
  <tr>
    <td><code>expressive-paragraph-01</code></td>
    <td>Paragraph</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>28px / 1.75rem<br>
      <strong>Line-height: </strong>36px / 2.25em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>quotation-01</code></td>
    <td>“Quote.”</td>
    <td>
      <strong>Type: </strong>IBM Plex Serif<br>
      <strong>Size: </strong>24px / 1.5rem<br>
      <strong>Line-height: </strong>30px / 1.875em<br>
      <strong>Weight: </strong>400 / Regular<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>quotation-02</code></td>
    <td>“Quote.”</td>
    <td>
      <strong>Type: </strong>IBM Plex Serif<br>
      <strong>Size: </strong>42px / 2.625rem<br>
      <strong>Line-height: </strong>50px / 3.125em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
</table>

### Display
_Warning_: Never use this style as the main headline.

<table>
  <tr>
    <th>Token</th>
    <th>Description</th>
    <th>Data</th>
  </tr>
  <tr>
    <td><code>display-01</code></td>
    <td>Display</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>54px / 3.375rem<br>
      <strong>Line-height: </strong>64px / 4em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>display-02</code></td>
    <td>Display</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>54px / 3.375rem<br>
      <strong>Line-height: </strong>64px / 4em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>0px<br>
    </td>
  </tr>
  <tr>
    <td><code>display-03</code></td>
    <td>Display</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>92px / 5.75rem<br>
      <strong>Line-height: </strong>102px / 6.375em<br>
      <strong>Weight: </strong>300 / Light<br>
      <strong>Letter-spacing: </strong>-.64px<br>
    </td>
  </tr>
  <tr>
    <td><code>display-04</code></td>
    <td>Display</td>
    <td>
      <strong>Type: </strong>BDSans<br>
      <strong>Size: </strong>92px / 5.75rem<br>
      <strong>Line-height: </strong>102px / 6.375em<br>
      <strong>Weight: </strong>600 / Semi-Bold<br>
      <strong>Letter-spacing: </strong>-.64px<br>
    </td>
  </tr>
</table>
