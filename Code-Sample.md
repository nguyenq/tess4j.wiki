The following code example shows common usage of the library. Make sure *.dll and tessdata folder are in the same directory and the search path, and the .jar files are in the classpath.

***
_**Windows Dependency:**_ The Tesseract Binaries shipped with Tess4J depend on the Visual C++ Redistributable for VS2013. This dependency must have to be installed on a Windows Machine before running Tess4J.
***

## JNA Interface Mapping Example
```java
import java.io.File;
import net.sourceforge.tess4j.*;

public class TesseractExample {

	public static void main(String[] args) {
		File imageFile = new File("eurotext.tif");
		/**
		 * JNA Interface Mapping
		**/
		Tesseract instance = Tesseract.getInstance();
		
		/**
		 * You either set your own tessdata folder with your custom language pack or
		 * use LoadLibs to load the default tessdata folder for you.
		 **/
		instance.setDatapath(LoadLibs.extractTessResources("tessdata").getAbsolutePath());

		try {
			String result = instance.doOCR(imageFile);
			System.out.println(result);
		} catch (TesseractException e) {
			System.err.println(e.getMessage());
		}
	}
}
```

## JNA Direct Mapping Example
```java
import java.io.File;
import net.sourceforge.tess4j.*;

public class TesseractExample {

	public static void main(String[] args) {
		File imageFile = new File("eurotext.tif");
		
		/**
		* JNA Direct Mapping
		**/
		Tesseract1 instance = new Tesseract1();
		
        /**
		 * You either set your own tessdata folder with your custom language pack or
		 * use LoadLibs to load the default tessdata folder for you.
		 **/
		instance.setDatapath(LoadLibs.extractTessResources("tessdata").getAbsolutePath());

		try {
			String result = instance.doOCR(imageFile);
			System.out.println(result);
		} catch (TesseractException e) {
			System.err.println(e.getMessage());
		}
	}
}
```

## JUnit HOCR Example
```java
@Test
public void testHOCRCreation() {

	String result = "";
	File imageFile =  new File(this.testResourcesDataPath, "eurotext.tif");
	/**
	 * JNA Interface Mapping
	 **/
	Tesseract instance = new Tesseract();
	
	/**
	 * You either set your own tessdata folder with your custom language pack or
	 * use LoadLibs to load the default tessdata folder for you.
	 **/
	instance.setDatapath(LoadLibs.extractTessResources("tessdata").getAbsolutePath());

	try {
		/**
		 * HOCR | Set the HOCR option in order to get the desired result from the doOCR method.
		 **/
		instance.setHocr(true);
		result = instance.doOCR(imageFile);
		System.out.println(result);
	} catch (TesseractException e) {
		System.err.println(e.getMessage());
	}

	assertTrue(result.contains("<div class='ocr_page'"));

}
```

More can be found under [UnitTest](https://github.com/nguyenq/tess4j/tree/master/src/test/java/net/sourceforge/tess4j) package.
Tutorial: [Development with Tess4J in NetBeans, Eclipse, and Command-line](http://tess4j.sourceforge.net/tutorial/)