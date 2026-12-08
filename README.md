# Glucose Viewer

English · [Русский](README.ru.md)

Open a LibreView CSV to explore your glucose readings on an interactive chart and in a table. The viewer is a single HTML file that runs in your browser and processes files on your device.

## Open your readings

1. Download [the offline HTML file](https://github.com/dnfedorenko/glucose-viewer/releases/download/v1.0.0/glucose-viewer-v1.0.0-offline.html) and save it to your device. You can also find it under **Assets** on the [v1.0.0 release page](https://github.com/dnfedorenko/glucose-viewer/releases/tag/v1.0.0).
2. Open the downloaded file on your device.
   - **Windows, macOS or Linux:** use a current version of Chrome, Edge or Firefox, or Safari on macOS. Drag the file into a browser tab or use the browser’s **Open File** command.
   - **Android:** open the file from **Downloads** and choose Chrome, Edge, Firefox or Samsung Internet if Android offers it. If the file manager only shows a preview, use an HTTPS copy of the viewer, such as a GitHub Pages deployment.
   - **iPhone or iPad:** open **Files → Share → Save in Documents**, then open the HTML inside Documents by Readdle. A hosted HTTPS copy can open directly in Safari. Two other App Store options advertise JavaScript support for local HTML. [Documents](https://support.readdle.com/documents/getting-started/add-files-to-documents) · [Local HTML Viewer](https://apps.apple.com/us/app/local-html-viewer/id6764436673) · [HTML Viewer – Sitecase](https://apps.apple.com/us/app/html-viewer-sitecase/id6762896369)
3. Sign in to the LibreView site for the country where your sensor is used. For a Russian account, use `libreview.ru`. Use the same account as the FreeStyle Libre app that reads the sensor, or the account your reader uploads to. In **Glucose History**, use the period selector on the left to check the desired range or the longest available one. Click **Download Glucose Data** at the top right and save the CSV. [Abbott’s export instructions](https://www.freestyle.abbott/en-us/support/faq/apps/downloading-glucose-data-from-the-freestyle-libre-3-app.html) · [LibreView guide for Russia](https://pat.libreview.ru/articles/qsg/)
4. In Glucose Viewer, click **Open CSV** and select the downloaded file. For **Source time zone**, use the zone of the phone or reader that recorded the readings, for example **UTC+03:00** if the device used UTC+3. Use **Open HTML** for a copy you previously saved with readings.

The CSV can include readings outside the period shown on the LibreView website. Set the exact range in Glucose Viewer after importing. [LibreView export behavior](https://teamdynamix.umich.edu/TDClient/210/DepressionCenter/Questions/Details/100073)

Choose a date range or a preset of 14, 21 or 30 days, then drag or swipe to move through time. Zoom with the buttons, wheel or a pinch gesture. To focus on readings above or below a threshold, pick **Greater than** or **Less than**, enter a value and choose mmol/L or mg/dL. Matching readings are highlighted on the chart and shown in the table.

Select a chart point or table row, then choose **Add note**. A note can hold up to 350 characters. The chart and table both mark readings with a note. To keep the notes for next time, save an HTML copy. The viewer starts in English and UTC+0. You can switch to Russian, choose light or dark mode and save favorite time zones.

The viewer was checked in Edge and WebKit with desktop and iPhone-sized profiles. The Documents workflow was checked on an iPhone.

## Keep adding to your history

Open your saved HTML and import a newer CSV into it. **Merge readings** is selected by default and adds new readings while removing overlap. Choose **Rebuild dataset** to keep only readings from the incoming CSV. **Keep existing notes** is on by default in both modes. Notes follow matching readings and remain listed under **Unmatched notes** if their reading is absent.

A matching timestamp, reading type and sensor serial number identify the same reading. The device name can help when a serial number is missing. If the incoming value differs for the same reading, the chart shows the new value once with a red conflict marker. Select the reading and open **Reading history** to see earlier values. The note stays attached to the reading.

## Save, share or print

**Save HTML** embeds the current dataset and view in a standalone file. It keeps the source and display time zones, favorites, language, theme, date range and zoom, sensor/scan and value filters, units, sorting, table page, selected reading and print options. It also embeds notes, previous values from import conflicts, and export metadata. Open the saved file on another device to restore those settings. A browser can also remember later view changes locally for that saved file.

Where the browser supports direct file access, **Save HTML** opens a picker the first time and can replace a file you select. Safari uses a download. **Download HTML with data** always creates a copy. To pass on the application itself, use **Download blank template**. That file opens without readings or saved preferences. [Browser support for direct file access](https://web-platform-dx.github.io/web-features-explorer/features/file-system-access/)

**Print / PDF** opens the browser’s print dialog. The A4 report uses 10 mm margins and follows the selected date range, time zone, language, filters and sort order. Choose three columns at 6 pt or four at 5 pt. The monochrome chart is optional and appears on the first page. **Include notes** is off by default. When enabled, choose two columns at 6 pt or three at 5 pt. Each printed note is limited to 50 characters, including the ellipsis when shortened. **Include latest export metadata** is also off by default and puts the latest import’s `Generated on` and `Generated by` on the first page. The saved HTML retains them for each CSV import.

## Which CSV exports open?

The viewer was originally developed and tested with a Russian FreeStyle Libre 2 export from `libreview.ru`. It should also accept LibreView CSV exports with these English column names and numeric glucose values.

| Field | Accepted header or format |
| --- | --- |
| Timestamp | `Device Timestamp` with day-first, month-first or year-first dates, 24-hour time or AM/PM. Two-digit years are read as 2000–2099. |
| Sensor readings | `Historic Glucose mmol/L` or `Historic Glucose mg/dL` |
| Scan readings | `Scan Glucose mmol/L` or `Scan Glucose mg/dL` |

At least one glucose column must be present. The viewer identifies units from headers or a unit column. For a CSV that leaves units unspecified, choose **mmol/L** or **mg/dL** in the import dialog. If day and month are ambiguous, choose their order there, too. The chart and table can display either unit.

A simple UTF-8 CSV with `timestamp,glucose_mmol_l,source` or `timestamp,glucose,unit,source` also works. Use ISO 8601 or a Unix timestamp in seconds or milliseconds, and `sensor` or `scan` as the source. An explicit offset in a timestamp takes precedence over the import time zone.

Public examples from the **United States** match the mg/dL headers and a month-first timestamp. A **United Kingdom** example matches the mmol/L headers, and a separate UK dataset documents a two-digit year. If the viewer does not recognise translated headers, try setting LibreView to English and exporting again. Use `YYYY-MM-DD` if LibreView offers it. [US patient and clinic examples](https://teamdynamix.umich.edu/TDClient/210/DepressionCenter/Questions/Details/100073) · [UK CSV example](https://www.diabetes.co.uk/forum/threads/freestyle-libre-2-how-to-upload-download-to-the-cloud-and-what-is-the-data-format.191102/) · [UK dataset date format](https://datadryad.org/dataset/doi:10.5061/dryad.qjq2bvqpk) · [LibreView date settings for raw exports](https://support.tidepool.org/hc/en-us/articles/4413124445972-Uploading-your-LibreView-CSV-data-with-Tidepool-Uploader)

Abbott also lists LibreView in **Canada, Ireland, France, Germany, Spain, Argentina, Brazil, Chile, Colombia, Mexico, Australia, New Zealand, India and Japan**. This list describes LibreView availability. For the viewer, check the headings and date format against the table above. App names and supported devices vary by market. [Abbott’s country and region list](https://pat.libreview.io/articles/qsg)
