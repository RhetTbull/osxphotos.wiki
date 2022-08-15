# Behavior of Photos in various scenarios

## Import

On Catalina/10.15.7, importing a photo by dragging it into Photos will set Title, Description, and Keywords from XMP fields.  Photos does not appear to read IPTC fields.

- XMP:Title --> Title
- XMP:Description --> Description
- XMP:Subject --> Keywords

## Export

On Catalina/10.15.7, exporting a selected photo using the `File > Export > Export 1 photo` sets the following fields:

- XMP:Description --> Description
- XMP:Title --> Title
- XMP:Subject --> Keywords
- IPTC:Keywords --> Keywords
- IPTC:Object Name --> Title
- IPTC:Caption-Abstract --> Description

