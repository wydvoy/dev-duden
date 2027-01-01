# Files, dates and formats

File types, dates and data formats.

### JSON (JavaScript Object Notation)
**Meaning:** A text format for structured data made of objects with named keys, arrays, strings, numbers, booleans and null. Nearly every language can read and write it, which makes it the usual format for web APIs and many config files.
**Usage:** "The API returns JSON, so just parse it and read the user field."
**Related:** YAML, XML, parsing, serialization
**Plain:** A simple way of writing data as text so different programs can exchange it. It pairs names with values, such as "name": "Sam".
**Simple:** A filled-in form where every answer has a label next to it, laid out the same way so anyone can read it.

### JSON vs YAML vs XML
**Meaning:** Three text formats for structured data. JSON is compact and strict and common in APIs, YAML relies on indentation and is easy to edit by hand in config files, and XML uses nested tags and suits documents and many older enterprise systems.
**Usage:** "Keep the API in JSON, but write the pipeline config in YAML so we can add comments."
**Related:** JSON, schema, configuration file, serialization
**Plain:** Three ways to write the same information down as text. They differ in how they look, how strict they are and where people tend to use them.
**Simple:** One recipe written as a tight table, as an indented outline, or with a labeled start and end around every item.

### plain text file
**Meaning:** A file that holds only characters, with no fonts, colors or hidden layout data. Any editor can open it, and source code, logs and many config files are plain text, which lets tools like Git compare them line by line.
**Usage:** "Don't paste the script into a word processor, save it as a plain text file."
**Related:** text editor, character encoding, binary file, Markdown
**Plain:** A file with just letters, numbers and symbols. There's no bold or pictures, so almost any program can read it.
**Simple:** A handwritten note with only words on it, compared with a glossy brochure full of design.

### PDF and document formats
**Meaning:** PDF (Portable Document Format) is built to look the same on every screen and printer, which makes it good for sharing finished documents. Formats such as DOCX or ODT are meant for editing, and their layout can shift between programs.
**Usage:** "Send the invoice as a PDF, and keep the editable file in the shared folder."
**Related:** file format, Markdown, export, rendering
**Plain:** Some document files are for changing the text, others are for reading it exactly as designed. PDF is the second kind.
**Simple:** A draft in pencil can still be rearranged. A printed and framed copy looks the same wherever you hang it.

### PNG, JPEG, WebP and SVG (image formats)
**Meaning:** PNG compresses without loss and supports transparency, which suits screenshots and sharp edges. JPEG drops some detail to make photos small, WebP can do both kinds with smaller files, and SVG stores shapes as text so it scales without blurring.
**Usage:** "Export the logo as SVG and the team photo as WebP."
**Related:** compression, raster vs vector graphics, lossy compression, transparency
**Plain:** Different picture file types suit different pictures. Photos, logos and screenshots each have a type that keeps them small or sharp.
**Simple:** You pack a cake in a box, a poster in a tube and clothes in a bag. Each kind of picture has its best container.

### raster vs vector graphics
**Meaning:** Raster images store a grid of colored pixels and blur or turn blocky when enlarged. Vector images store shapes such as lines and curves that are redrawn at any size, which suits logos and icons but not photographs.
**Usage:** "Ask for a vector version of the logo, this raster one falls apart on a big screen."
**Related:** pixel, SVG, resolution, rendering
**Plain:** One kind of picture is made of tiny colored dots. The other is a set of drawing instructions that stays sharp however big you make it.
**Simple:** A mosaic enlarged shows big tiles. The instruction "draw a circle" gives a smooth circle at any size.

### MIME type (content type)
**Meaning:** A label such as text/html or image/png that says what kind of data a file or message carries. Browsers and mail programs use it to decide how to handle the content, so a wrong label can make a page download instead of display.
**Usage:** "The server sends the script with the wrong MIME type, so the browser refuses to run it."
**Related:** Content-Type header, HTTP header, file extension, magic bytes
**Plain:** A tag that tells the receiving program "this is a picture" or "this is a web page". MIME started as a standard for email attachments.
**Simple:** The label on a parcel saying "glass" or "books" so whoever receives it knows how to handle it.

### magic bytes (file signature)
**Meaning:** A fixed pattern of bytes, usually at the start of a file, that identifies its real format regardless of the file name. Tools and upload checks read it, since a file extension can be renamed to anything.
**Usage:** "It's named .jpg, but the magic bytes say it's a ZIP archive."
**Related:** file extension, MIME type, binary file, hex dump
**Plain:** The first few bytes of many files act as a hidden ID that says what the file really is.
**Simple:** A jar labeled "sugar" may hold salt. Tasting a grain tells you what's really inside, whatever the label says.

### hex dump (hex editor)
**Meaning:** A view of a file's or memory's raw bytes written as hexadecimal numbers, usually with the readable characters beside them. A hex editor also lets you change those bytes, which helps with inspecting binary formats and damaged files.
**Usage:** "Do a hex dump of the first line, I bet there's an invisible byte in front of it."
**Related:** byte, hexadecimal, binary file, byte order mark (BOM)
**Plain:** A way to look at the exact numbers a file is made of. Hexadecimal is counting with sixteen digits, 0 to 9 and then A to F.
**Simple:** Instead of reading a word, you check it letter by letter, including spaces you would normally never notice.

### whitespace (tabs vs spaces)
**Meaning:** Characters such as spaces, tabs and line breaks that leave blank room in text. Teams argue whether to indent with tabs or spaces, and in languages such as Python the indentation changes what the code means, so a project picks one and enforces it.
**Usage:** "The diff is all whitespace because your editor turned every tab into spaces."
**Related:** indentation, code formatter, EditorConfig, coding style
**Plain:** The invisible characters that create gaps in a file. Computers see a difference between a tab and several spaces, even when both look alike.
**Simple:** Two lines look equally indented on screen, but one was made with one big step and the other with four small ones.

### trailing comma and trailing whitespace
**Meaning:** A trailing comma follows the last item in a list, and trailing whitespace is invisible space at the end of a line. Many languages allow the comma and it keeps diffs small, but standard JSON rejects it. Trailing spaces are usually removed automatically.
**Usage:** "The config won't load because of a trailing comma after the last entry."
**Related:** JSON, syntax error, linter, code formatter
**Plain:** A leftover comma or space at the very end of something. Sometimes it's harmless, sometimes it stops a file from being read.
**Simple:** Writing "eggs, milk," on a list and leaving the reader wondering what should come after the last comma.

### case sensitivity
**Meaning:** Whether a system treats upper and lower case as different characters, so that File.txt and file.txt are two names. Linux file systems usually do, while Windows and macOS usually don't by default, which causes bugs that appear only after deployment.
**Usage:** "The import works on your Mac but fails on the Linux server because the file name has a capital U."
**Related:** file system, naming convention, camelCase, portability
**Plain:** Some systems see "Photo" and "photo" as the same thing, others as two different things.
**Simple:** One doorman lets in anyone named anna. A stricter one turns you away because the list says Anna with a capital A.

### URL encoding (percent encoding)
**Meaning:** A way to write characters that aren't safe in a web address as a percent sign followed by two hexadecimal digits per byte, so a space becomes %20. It keeps characters like & or ? in a value from being read as part of the address structure.
**Usage:** "Encode the search term before you put it in the URL, otherwise the ampersand cuts it off."
**Related:** URL, query string, character encoding, escaping
**Plain:** Web addresses may only contain certain characters. Others are swapped for a short code the server turns back.
**Simple:** Spelling out a tricky name with codes on the phone so the other side writes it down exactly right.

### HTML entities (escaping HTML)
**Meaning:** Codes such as `&lt;` for a less-than sign and `&amp;` for an ampersand, used so a browser shows a character instead of reading it as markup. Escaping user input this way is a basic defense against cross-site scripting.
**Usage:** "Escape the comment text, or someone's angle brackets end up as real tags on the page."
**Related:** cross-site scripting (XSS), sanitizing input, HTML, escaping
**Plain:** Some symbols have a special job in web pages. A code lets you show the symbol itself without triggering that job.
**Simple:** Putting a stage direction in quotation marks so the actor reads the words aloud instead of acting them out.

### ISO 8601 (date format)
**Meaning:** An international standard for writing dates and times from the largest unit to the smallest, such as 2024-05-31T14:30:00Z. It avoids confusion between day and month, and dates in the same format and time zone sort correctly as text.
**Usage:** "Store the timestamp in ISO 8601 with the offset, not as 05/06/24."
**Related:** timestamp, UTC, time zone, serialization
**Plain:** One agreed way to write dates, year first, then month, then day, so nobody mixes up May 6 with June 5.
**Simple:** Labeling photo folders 2024-05-31 keeps them in time order just by sorting the names.

### time zone (UTC, offset)
**Meaning:** A region's rules for local time, described as an offset from UTC (Coordinated Universal Time) that can change with daylight saving or by law. Software usually stores moments in UTC and converts to local time for display, while future local events also need the zone name.
**Usage:** "The report is off by two hours because we save local time without the time zone."
**Related:** timestamp, ISO 8601, daylight saving time bug, locale
**Plain:** Clocks show different times around the world. Programs need to know which clock a time refers to, or things happen too early or too late.
**Simple:** "Call me at nine" means little until you say nine where. Nine in Berlin is the middle of the night in New York.

### daylight saving time bug (clock change bug)
**Meaning:** A fault caused by local clocks jumping forward or back, so that one hour doesn't exist and another happens twice. Scheduled jobs may be skipped or run again, and a day isn't always 24 hours long.
**Usage:** "The nightly billing job ran twice when the clocks went back, schedule it in UTC."
**Related:** time zone, UTC, cron job, timestamp
**Plain:** When clocks change in spring or autumn, programs that trust the wall clock can get confused.
**Simple:** An alarm set for 2:30 never rings on the night the clock jumps from 2 straight to 3.

### year 2038 problem (Y2K38)
**Meaning:** Systems that count seconds since the start of 1970 in a signed 32-bit integer run out of room in January 2038 and wrap to a date in 1901. The fix is a 64-bit time type, which is hardest to roll out on old embedded devices.
**Usage:** "That sensor firmware still uses 32-bit time, so it has a year 2038 problem."
**Related:** Unix time, integer overflow, 64-bit, legacy system
**Plain:** Many computers count time as one big number, and older ones will run out of space for it in 2038.
**Simple:** A car's mileage counter that rolls from all nines back to zero, except here the date jumps back by over a century.

### Y2K bug (year 2000 problem)
**Meaning:** Older software stored years with two digits, so the year 2000 looked like 1900 and broke date sorting and calculations. Years of fixing and testing before the date kept most failures small.
**Usage:** "Saving the year as two digits again is just asking for another Y2K."
**Related:** year 2038 problem, legacy system, date format, technical debt
**Plain:** To save space, old programs wrote 99 instead of 1999. When 00 arrived, some thought it came before 99.
**Simple:** A form with only two boxes for the year can't tell a child born in 2005 from someone born in 1905.

### leap year and leap second
**Meaning:** Leap years add February 29, in years divisible by 4 except centuries not divisible by 400. Leap seconds are occasional extra seconds added to UTC to match the Earth's rotation. Code that assumes fixed year or minute lengths can fail on both.
**Usage:** "Don't add 365 days to get next year's date, leap years will bite you."
**Related:** UTC, date library, Unix time, time zone
**Plain:** The calendar sometimes gets an extra day, and official time has sometimes had an extra second. Programs that forget this make mistakes.
**Simple:** Someone born on February 29 makes a naive birthday reminder stay silent for three years out of four.

### locale (language and region setting)
**Meaning:** A setting such as en-US or de-DE that tells software how to format dates, numbers and currency, how to sort text and which translation to show. Code that ignores it may read 1,5 as fifteen or fail on another user's computer.
**Usage:** "The test fails only on German machines because the locale uses a comma as the decimal separator."
**Related:** localization, internationalization, character encoding, date format
**Plain:** The language and country choice on a device. It decides things like whether a date shows day or month first.
**Simple:** The same price appears as 1,234.50 in the US and 1.234,50 in Germany.

### internationalization vs localization (i18n, l10n)
**Meaning:** Internationalization is preparing software so it can work in many languages and regions, for example by keeping text out of the code. Localization is then adapting it for one of them, including translation, formats and images. The short forms count the letters left out.
**Usage:** "We did the i18n work last sprint, so l10n for French is mostly translating the text files."
**Related:** locale, translation file, Unicode, right-to-left text
**Plain:** First you build a program so its words can be swapped, then you swap them for each country.
**Simple:** Building a picture frame that fits any photo is step one. Choosing the photo for each room is step two.

### right-to-left text (RTL)
**Meaning:** Writing that runs from right to left, as in Arabic and Hebrew. Supporting it means mirroring much of the layout, such as menus and arrows, and handling mixed lines where numbers or English words still read left to right.
**Usage:** "Use start and end instead of left and right in the styles, so the RTL version mirrors itself."
**Related:** localization, Unicode, CSS logical properties, layout
**Plain:** Some languages are read starting on the right. Apps for them need to be flipped, not only translated.
**Simple:** A comic made for right-to-left readers starts at what others would call the back cover.

### emoji and grapheme cluster
**Meaning:** A grapheme cluster is what a reader sees as one character, even when it is built from several Unicode code points, as with many emoji or accented letters. Counting or cutting text by bytes or code units can split it and show broken symbols.
**Usage:** "The name got cut in the middle of an emoji, truncate by grapheme cluster instead."
**Related:** Unicode, code point, UTF-8, string length
**Plain:** One little picture on your screen can secretly be several pieces glued together. Programs that chop between the pieces show garbage.
**Simple:** A family emoji can be three or four people joined by invisible glue, which is why its length surprises you.

### bitrate
**Meaning:** The amount of data used for each second of audio or video, measured for example in kilobits or megabits per second. A higher bitrate generally keeps more detail but makes bigger files and needs a faster connection.
**Usage:** "Lower the bitrate of the intro video, it stutters on mobile data."
**Related:** codec, compression, resolution, bandwidth
**Plain:** How much information is spent on every second of sound or picture. More usually looks or sounds better and takes more space.
**Simple:** Painting each second with more brush strokes gives a finer picture, but it takes more paint and longer to carry.

### QR code
**Meaning:** A square two-dimensional barcode that stores text, often a link, and can be read by a camera. QR stands for Quick Response, and built-in error correction lets it scan even when partly damaged or covered.
**Usage:** "Put a QR code on the setup screen so people can pair their phone without typing."
**Related:** barcode, URL, deep link, error correction
**Plain:** The square pattern of black and white blocks you point a phone camera at, usually to open a web page.
**Simple:** A sticker on a parking meter that opens the payment page, so nobody has to type the address.

### log file
**Meaning:** A file where a program writes down events, warnings and errors, usually one per line with a timestamp. It is the first place to look when something failed while nobody was watching, and it should not contain passwords or other secrets.
**Usage:** "Check the log file around 3 a.m., the service says why it restarted."
**Related:** logging, log level, timestamp, log rotation
**Plain:** A diary that a program keeps about what it did and what went wrong.
**Simple:** A night guard's notebook: when each door was checked and what seemed odd, so you can read it the next morning.

### temporary file (tmp)
**Meaning:** A file created to hold data for a short time, such as a download in progress or an intermediate result, usually in the system's temp folder. The program should delete it afterwards and give it a unique name so others can't clash with it.
**Usage:** "Write to a temp file first and rename it, so nobody reads a half-written one."
**Related:** cache, atomic write, file system, cleanup
**Plain:** A scratch file a program uses while working and then should throw away. Forgotten ones slowly fill the disk.
**Simple:** The scrap paper you use for a calculation and toss once the answer is written down properly.

### INI file (.ini)
**Meaning:** A simple text format for settings, made of name=value lines grouped under section headings in square brackets. There is no single strict standard, so programs differ on comments, quoting and nesting.
**Usage:** "Add the port under the server section of the INI file."
**Related:** configuration file, key-value pair, TOML, YAML
**Plain:** An easy-to-read settings file. Each line names a setting and gives its value.
**Simple:** A settings sheet with headings like [display] and lines like volume=70 that you can change in any text editor.

### template (templating)
**Meaning:** Text or a document with placeholders that a program fills with real data, as in emails, web pages and config files. A template engine handles the substitution and often adds loops, conditions and escaping.
**Usage:** "Don't build the email by gluing strings together, use a template with a placeholder for the name."
**Related:** template engine, placeholder, string interpolation, server-side rendering
**Plain:** A ready-made text with gaps. The program fills the gaps differently for each person or case.
**Simple:** A party invitation printed with "Dear ____" that you complete by hand for each guest.

### semantic markup
**Meaning:** Markup that says what content is, using elements such as headings, lists, navigation and buttons, instead of only how it should look. Screen readers and search engines depend on that structure.
**Usage:** "Use a real button element, not a styled div, so the markup stays semantic."
**Related:** HTML, accessibility, screen reader, SEO
**Plain:** Labeling the parts of a page by their purpose, so software can understand what is a title, a menu or a button.
**Simple:** Moving boxes marked "kitchen" and "books" help anyone who unpacks. Boxes that are only colored nicely don't.

### slug (URL slug)
**Meaning:** The readable part of a web address that names one page, such as how-to-reset-password. It is usually made from the title in lowercase with hyphens and should stay stable, because changing it breaks existing links unless you redirect.
**Usage:** "Fix the typo in the slug, but add a redirect from the old one."
**Related:** URL, permalink, routing, redirect
**Plain:** The words at the end of a web address that tell you what the page is about.
**Simple:** example.com/blog/easy-bread tells you more than example.com/blog/83741 before you even click.
