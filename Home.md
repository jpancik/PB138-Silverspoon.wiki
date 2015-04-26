Silverspoon Camel Routes Vizualizace

Toto zadání vychází z potřeb projektu http://www.silverspoon.io/

Projekt silverspoon projekt používá integrační rámec Apache Camel k naprogramování známých zařízení BeagleBoneBlack, Raspberry Pi B+, CubieBoard 2. Vaším cílem bude vizualizovat Camel route konfiguraci. Každé zařízení z výše uvedených platforem je v realitě vizuálně odlišné (deska vypadá trochu jinak). V základní verzi vašeho řešení nemusíte rozlišovat různé vzhledy desek. V pokročilé verzi bude možné, aby uživatel zvolil o jakou desku se jedná a vy vizualizujete desku, která bude podobná té reálné.
Apache Camel je konfigurován pomocí XML konfigurace jak můžete vidět níže. Vizualizace má za cíl toto XML Camelu zobrazit v uživatelsky přívětivém formátu - tedy grafickém - pomocí SVG. Předpokládá se že Camel soubor bude obsahovat pouze 1 definici route bez pokročilého směrování

V této první ukázce vstupu/výstupu není zaznačená přesná pozice PINu na vstupu a zároveň není přesně vizualizovaná deska cílové platformy.
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:camel="http://camel.apache.org/schema/spring" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.springframework.org/schema/beans http://w
  <bean id="webCamBean" class="org.jboss.qa.camel.WebCamBean">
    <property name="picturesDirectory" value="/var/www/pictures"/>
    <property name="outName" value="picture"/>
    <property name="baseUrl" value="http://cubieboard/pictures"/>
  </bean>
  <camelContext trace="false" xmlns="http://camel.apache.org/schema/spring">
    <route customId="true" id="iot-door-bell-route">
      <from uri="gpio://ph7?value=HIGH" />
      <to uri="bean:webCamBean?method=getPicture" />
      <to uri="mqtt://iot-demo?host=tcp://localhost:1883&amp;publishTopicName=IotDemo"/>
    </route>
  </camelContext>
</beans>
```

![](https://lh3.googleusercontent.com/iZHJyxPGw4f9J_pyagbG5ZCRqs_Bd8ro0EwbI7KEw8VZMmqtr05FLnlh2_RHqSfWu2X1_oEeiKKmpTJGswSgxsyhyghXZcNyfwXGce6oF5MAMjeP7zndaldJm740h3hOkWX5mkg)

Zde je ukázka kde je specifikované i přesnou pozici PINu a bylo možné vybrat cílovou platformu (podporované BeagleBoneBlack, Raspberry Pi B+, CubieBoard 2)

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:camel="http://camel.apache.org/schema/spring" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.springframework.org/schema/beans http://w
  <bean id="webCamBean" class="org.jboss.qa.camel.WebCamBean">
    <property name="picturesDirectory" value="/var/www/pictures"/>
    <property name="outName" value="picture"/>
    <property name="baseUrl" value="http://cubieboard/pictures"/>
  </bean>
  <camelContext trace="false" xmlns="http://camel.apache.org/schema/spring">
    <route customId="true" id="iot-door-bell-route">
      <from uri="gpio://P8_8?value=HIGH" />
      <to uri="bean:webCamBean?method=getPicture" />
      <to uri="mqtt://iot-demo?host=tcp://localhost:1883&amp;publishTopicName=IotDemo"/>
    </route>
  </camelContext>
</beans>
```

![](https://lh3.googleusercontent.com/SsP1TnjPqcpwyE1CysaNpnINofpLOrpgYkPXwgbaFJaSbcPjgY01KWUFiFIWfEYXRPiPSMqPKTfNwPAQUG5NosVIaMbROoi70exWzKBxyitxuw7Jg-llXrm2P_WewHa1yfdWboc)

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:camel="http://camel.apache.org/schema/spring" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.springframework.org/schema/beans http://w
  <bean id="webCamBean" class="org.jboss.qa.camel.WebCamBean">
    <property name="picturesDirectory" value="/var/www/pictures"/>
    <property name="outName" value="picture"/>
    <property name="baseUrl" value="http://cubieboard/pictures"/>
  </bean>
  <camelContext trace="false" xmlns="http://camel.apache.org/schema/spring">
    <route customId="true" id="iot-door-bell-route">
      <from uri="gpio://P1_11?value=HIGH" />
      <to uri="bean:webCamBean?method=getPicture" />
      <to uri="mqtt://iot-demo?host=tcp://localhost:1883&amp;publishTopicName=IotDemo"/>
    </route>
  </camelContext>
</beans>
```

![](https://lh4.googleusercontent.com/kpWeQkU3KDVn27iMnRPGCr-tJVB5XXzmycoAxNM3cBjN7W7xmMhKKmJ5XD8ZdVufMjbMhE6zgboDmM5xklrM_Vy6AbfTSAYLSE9veLRfGWD0ywW39sXaw85F9JKBZ9uEv4Pq1bU)