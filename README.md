# musical-telegram
import java.io.*;
import java.net.*;

public class TorHttpExample {

    public static void main(String[] args) throws Exception {

        Proxy proxy = new Proxy(
                Proxy.Type.SOCKS,
                new InetSocketAddress("127.0.0.1", 9050)
        );

        URL url = new URL("http://exampleonionaddress.onion");
        URLConnection connection = url.openConnection(proxy);

        BufferedReader in = new BufferedReader(
                new InputStreamReader(connection.getInputStream())
        );

        String inputLine;
        while ((inputLine = in.readLine()) != null)
            System.out.println(inputLine);

        in.close();
    }
}
