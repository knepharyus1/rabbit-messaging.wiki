     import java.io.IOException;

     import java.util.concurrent.TimeoutException;

     import org.apache.commons.configuration.ConfigurationException;

     import knepharyus1.messaging.rabbitmq.client.Producer;

     public class MessageProducer {
	
     	public static void main(String[] args) throws ConfigurationException, IOException, TimeoutException {
		Producer producer = new Producer("/path/to/MessageHandlerConfig.xml");
		producer.floodQueue(args[0], 100);
				
	}

     }
