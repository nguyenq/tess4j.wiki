**This page in under construction.**  
**Please be patient, we are gathering all the information together along testing.**

Tess4J is being developed and tested with Java 32-bit on Windows and Linux.

## Instructions

The Tesseract OCR DLL file, language data for English, and sample images are bundled with the program. [Language data packs](http://code.google.com/p/tesseract-ocr/downloads/list) for Tesseract should be decompressed and placed into the tessdata folder.

**Update**: For 64-bit JVM on Windows, try the 64-bit Tesseract and Leptonica DLLs from [Tesseract .NET wrapper](https://github.com/charlesw/tesseract/tree/master/src/lib/TesseractOcr/x64) project. These DLLs were built with VS2012/VS2013 and therefore depend on the [Visual C++ Redistributable for VS2012](http://www.microsoft.com/en-us/download/details.aspx?id=30679) or [Visual C++ Redistributable for VS2013](http://www.microsoft.com/en-au/download/details.aspx?id=40784).

The Linux shared object library (libtesseract.so) equivalent to the DLL is available in Tesseract 3.02, which can be built from the source with the instructions given in Tesseract Wiki.

Tess4J can be built and unit tested using [Apache Ant](http://ant.apache.org/) and [JUnit](http://www.junit.org/). Unzip the [source](http://code.google.com/p/tesseract-ocr/source/checkout) and execute at the command line:

`ant test`

_Notes_: On platforms that do not have UTF-8 as their default charset, the output text may have character encoding issues. You may need to set the default character encoding for your program that calls Tess4J by supplying the JVM with the command-line option -Dfile.encoding=UTF8 or setting the environment variable JAVA_TOOL_OPTIONS to -Dfile.encoding=UTF8 for version 1.0. This is no longer needed for version 1.1.

Support for PDF documents is available through [GPL Ghostscript](http://sourceforge.net/projects/ghostscript/files/GPL%20Ghostscript/), which should be installed and included in system path.

Images intended for OCR should have at least 200 DPI in resolution, typically 300 DPI, 1 bpp (bit per pixel) monochome or 8 bpp grayscale uncompressed TIFF or PNG format. PNG is usually smaller in size than other image formats and still keeps high quality due to its employing lossless data compression algorithms; TIFF has the advantage of the ability to contain multiple images (pages) in a file.

## Log4J
As mentioned in [#13](https://github.com/nguyenq/tess4j/issues/13) some warnings can show up when using Tess4J. Depending on which project you have you may control the log messages by adding an log4j.properties file to it.
Here an log4j.properties example:[tess4j/src/test/resources/log4j.properties](https://github.com/nguyenq/tess4j/blob/master/src/test/resources/log4j.properties)

### References

* [Tesseract OCR](http://code.google.com/p/tesseract-ocr/)
* [Hacking TesseractHacking Tesseract](http://tesseract-ocr.repairfaq.org/)
* [Java Advanced Imaging Image I/O Tools](https://java.net/projects/jai-imageio)
* [Java Native Access (JNA)](https://github.com/twall/jna)
* [Dynamic-Link Library Search Order](http://msdn.microsoft.com/en-us/library/windows/desktop/ms682586(v=vs.85).aspx)
* Tutorial: [Development with Tess4J in NetBeans, Eclipse, and command-line](http://tess4j.sourceforge.net/tutorial/)