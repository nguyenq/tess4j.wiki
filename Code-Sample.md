The following code example shows common usage of the library. Make sure *.dll and tessdata folder are in the same directory and the search path, and the .jar files are in the classpath.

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

		try {
			String result = instance.doOCR(imageFile);
			System.out.println(result);
		} catch (TesseractException e) {
			System.err.println(e.getMessage());
		}
	}
}
```
More can be found under [UnitTest](https://github.com/nguyenq/tess4j/tree/master/src/test/java/net/sourceforge/tess4j) package.

Tutorial: [Development with Tess4J in NetBeans, Eclipse, and Command-line](http://tess4j.sourceforge.net/tutorial/)