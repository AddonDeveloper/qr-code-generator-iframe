# QR Code Generator iFrame

Embeddable QR code generator iframe.

## Description

This repository provides a simple iframe integration for a QR code generator.

## Embed Code

Add the following iframe code to your website:

```html
<iframe
  src="https://freeqrco.de/iframe.php"
  width="100%"
  height="900"
  style="border:0; max-width:100%;"
  loading="lazy">
</iframe>
```

## Language

You can set the iframe language by adding the `lang` parameter to the iframe URL.

### German

```html
<iframe
  src="https://freeqrco.de/iframe.php?lang=de-DE"
  width="100%"
  height="900"
  style="border:0; max-width:100%;"
  loading="lazy">
</iframe>
```

### English

```html
<iframe
  src="https://freeqrco.de/iframe.php?lang=en"
  width="100%"
  height="900"
  style="border:0; max-width:100%;"
  loading="lazy">
</iframe>
```
## Color Customization

You can customize the primary color of the iframe by adding the `color_primary` parameter to the iframe URL.

The color value must be a HEX color code without `#`.

### Example: Dark Blue

```html
<iframe
  src="https://freeqrco.de/iframe.php?lang=en&color_primary=00008B"
  width="100%"
  height="900"
  style="border:0; max-width:100%;"
  loading="lazy">
</iframe>
```

### German Example

```html
<iframe
  src="https://freeqrco.de/iframe.php?lang=de-DE&color_primary=00008B"
  width="100%"
  height="900"
  style="border:0; max-width:100%;"
  loading="lazy">
</iframe>
```

### Color Examples

| Color | HEX value | URL parameter |
|---|---:|---|
| Dark Blue | `00008B` | `color_primary=00008B` |
| Black | `000000` | `color_primary=000000` |
| Red | `FF0000` | `color_primary=FF0000` |
| Green | `008000` | `color_primary=008000` |
| Purple | `800080` | `color_primary=800080` |

## URL Parameters

You can combine language and color parameters:

```text
https://freeqrco.de/iframe.php?lang=en&color_primary=00008B
```

```text
https://freeqrco.de/iframe.php?lang=de-DE&color_primary=00008B
```

## Usage

1. Copy one of the iframe codes above.
2. Paste it into the HTML of your website.
3. The QR code generator will be displayed directly on your page.

## Recommended Size

The iframe is designed to work well with:

```html
width="100%"
height="900"
```

You can adjust the height if your layout requires more or less space.

## License

This project is licensed under the MIT License.

## Docs

https://freeqrco.de/docs/embed-a-qr-code-generator-on-your-website-with-an-iframe/
