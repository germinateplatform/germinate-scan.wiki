The **Settings** activity can be reached from the [[Menu Drawer]] by clicking on **Settings**.

<img src="images/germinate-scan-settings.png" alt="Main" width="540"/>

# General settings

## Number of barcodes

The number of barcodes determines how many barcodes Germinate Scan associates with each other, i.e. how many barcodes are stored "per row". If you would like to scan key-value-pairs, then set this setting to a value of `2` (key and value). If for example you want to have a key, a category and a value, then select `3`.

## Delete barcode token

Scanning the wrong barcode can happen quite easily. Germinate Scan makes deleting wrong barcodes easy. You can define the so called **Delete barcode token** (a barcode). Whenever you scan this barcode, Germinate Scan will delete the barcode you scanned before. It therefore acts as an "undo" feature.

To change the token, click on the setting and scan your new delete token.

## Delete row token
Similar to the previous token, the **Delete row token** deletes the last row in the overview.

To change the token, click on the setting and scan your new delete token.

## Null/skip token

Similar to the delete token, you can also define a **Null/skip token**. Whenever you scan this barcode, Germinate Scan will skip the next "cell" in the row. If this cell is the last in the row, it will continue in the new row. This feature can be useful, if, for example, there is no valid value for the key of the row.

To change the token, click on the setting and scan your new null token.

# Appearance

## Switching themes
Germinate Scan currently supports two themes: A light theme for bright environments and a dark theme for environments with little light. Switching between them can significantly improve the readability and also make scanning easy on the eyes.

To switch between the dark and light theme, click on the switch button on the right.
<img src="images/germinate-scan-change-theme-dark.png" alt="Main" width="540"/>

# Miscellaneous

## Use voice feedback

Germinate Scan can read out scanned barcodes. This is done using the Text-To-Speech (TTS) software included on most Android devices. After enabling this feature, Germinate Scan will read out every new barcode you scan. This is particularly useful if you want to verify that you scanned the correct barcode. Not that the language-pack for your locale may need to be downloaded before this feature can be used, so make sure you have an internet connection available.

## Export format
The [[Export format]] activity can be reached by pressing on the **Export format** entry.

## Show EULA
When you first use Germinate Scan, you are asked to accept the EULA. If you want to remind yourself of the content of the EULA, click on this setting.