```java
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.IntBuffer;
import java.nio.ShortBuffer;


public class ByteUtil {
	
	public static void pack(String pattern, String str) {
		String[] patterns = pattern.split("\\s+");
		for (String p : patterns) {
			char ch = p.charAt(0);
			switch (ch) {
			case 'c':
				break;
			case 'C':
				break;
				
			case 's':
				break;
			case 'S':
				break;
				
			case 'l':
				break;
			case 'L':
				break;
				
			case 'q':
				break;
			case 'Q':
				break;
				
			case 'i':
				break;
			case 'I':
				break;
				
			case 'n':
				break;
			case 'N':
				break;
				
			case 'v':
				break;
			case 'V':
				break;
				
			case 'a':
				break;
			case 'A':
				break;
			
			case 'b':
				break;
			case 'B':
				break;
			
			case 'h':
				break;
			case 'H':
				break;
			
			case 'Z':
				break;
			}
		}
	}
	
	public static void pack(String pattern, byte[] buf) {
		
	}
	
	public static void unpack(String pattern, String str) {
		
	}
	
	public static void unpack(String pattern, byte[] buf) {
		
	}
	
	public static short unpack_n(byte[] bytes) {
	    ByteBuffer byteBuf = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN);
	    ShortBuffer shortBuf = byteBuf.asShortBuffer();
	    return shortBuf.get();
	}
	
	public static short[] unpack_nStar(byte[] bytes) {
	    ByteBuffer byteBuf = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN);
	    ShortBuffer shortBuf = byteBuf.asShortBuffer();
	    short[] shorts = new short[shortBuf.remaining()];
	    shortBuf.get(shorts);
	    return shorts;
	}
	
	public static int unpack_N(byte[] bytes) {
	    ByteBuffer byteBuf = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN);
	    IntBuffer intBuf = byteBuf.asIntBuffer();
	    return intBuf.get();
	}
	
	public static int[] unpack_NStar(byte[] bytes) {
	    ByteBuffer byteBuf = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN);
	    IntBuffer intBuf = byteBuf.asIntBuffer();
	    int[] integers = new int[intBuf.remaining()];
	    intBuf.get(integers);
	    return integers;
	}
	
	public static void main(String[] args) {
		/*
		byte[] a = {
			0, 0, 0, 1, 
			0, 0, 0, -127
		};
		int[] b = ByteUtil.unpack_NStar(a);
		
		for (int i : b) {
			System.out.println(i);
		}
		*/
		
		ByteUtil.pack("A B C*", "");
		
	}

}
```