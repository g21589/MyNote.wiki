```java
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.IntBuffer;
import java.nio.ShortBuffer;


public class ByteUtil {
	
	public void pack(String pattern, String str) {
		
	}
	
	public void pack(String pattern, byte[] buf) {
		
	}
	
	public void unpack(String pattern, String str) {
		
	}
	
	public void unpack(String pattern, byte[] buf) {
		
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
		
		byte[] a = {
			0, 0, 0, 1, 
			0, 0, 0, -127
		};
		int[] b = ByteUtil.unpack_NStar(a);
		
		for (int i : b) {
			System.out.println(i);
		}

	}

}
```