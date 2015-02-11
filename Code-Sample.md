**This page in under construction.**  
**Please be patient, we are gathering all the information together along testing.**

The following code example shows common usage of the library. Make sure *.dll and tessdata folder are in the same directory and the search path, and the .jar files are in the classpath.

    package net.sourceforge.tess4j.example;

    import java.io.File;
    import net.sourceforge.tess4j.*;

    public class TesseractExample {

        public static void main(String[] args) {
            File imageFile = new File("eurotext.tif");
            Tesseract instance = Tesseract.getInstance();  // JNA Interface Mapping
            // Tesseract1 instance = new Tesseract1(); // JNA Direct Mapping

            try {
                String result = instance.doOCR(imageFile);
                System.out.println(result);
            } catch (TesseractException e) {
                System.err.println(e.getMessage());
            }
        }
    }
More can be found under [UnitTest](http://sourceforge.net/p/tess4j/code/200/tree/Tess4J_3/trunk/test/net/sourceforge/tess4j/) package.

Tutorial: [Development with Tess4J in NetBeans, Eclipse, and Command-line](http://tess4j.sourceforge.net/tutorial/)