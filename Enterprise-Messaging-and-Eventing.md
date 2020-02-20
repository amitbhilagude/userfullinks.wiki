1. Messaging vs Eventing

      Messaging is pull based and need schedule to pull message. Eventing is reactive messaging automatically triggered.
2. Service bus vs Storage queue
      Service bus supports message size upto 1 mb, additional features like dead latters, topics , subscriptions and reliablity.
3. Service bus explorer
      Good tool for Service bus, Relay and Event Hub
4. Service bus relay
      1. Hybrid connection
            1. Point to point connection
            2. File which sends is called listener and it needs to always in listening mode. Sender can send request to get that file.
            3. What is best practice to keep listener running mode for sending file to on-prem to cloud?
            4. What is best practices to keep listener running mode in cloud and sender request from on-prem? 
      2. WCF Relay 

         
