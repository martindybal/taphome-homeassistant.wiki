# Jak přidat Home Assistant zařízení do TapHome.

## TapHome 2022.2+

1. Hardware > Přidat > Packet parser
1. Nastavit modul. IP i port můžete mít jiný, TapHome Core musí vidět v síti HA)
  1. IP Address `homeassistant.local`
  1. Port `8123`
  1. Vytvořit proměnnou `Token`
    1. Vygenerovat token v HA
      1. http://homeassistant.local:8123/profile
      1. Tokeny s dlouhou životností
      1. Hodnotu uložte do proměnné
      
      ![image](https://user-images.githubusercontent.com/7644099/208363261-9a7b1b37-9c8b-46b7-91a2-a8f0ab9a530d.png)
1. Přidat zařízení
1. Do skriptů si nastavte vlastní `entityId`
1. read digital output script 
  Internal poll interval: 10000
  ```
  var entityId := "switch.socket_2";
  var response := SENDHTTPREQUEST("/api/states/" + entityId, "GET", "", "Authorization:Bearer " + Token, "Content-Type: application/json");

  if(response.IsSuccess = 1)
      var state := PARSEJSON(response.Content, "state");
      if state = "on"
          return(1);
      else
          return(0);
      end
  else
      return(Null);
  end
  ```
  ![image](https://user-images.githubusercontent.com/7644099/208364148-f18343e0-04da-415b-9afa-5065848f31ee.png)
1. write digital output script 
  ```
  var entityId := "switch.socket_2";
  var operation := "";

  if St = 1
      operation := "turn_on";
  else
      operation := "turn_off";
  end

  var content := "{\"entity_id\": \"" + entityId + "\"}";
  var response := SENDHTTPREQUEST("/api/services/switch/" + operation, "Post", content, "Authorization:Bearer " + Token, "Content-Type: application/json");
  ```
  ![image](https://user-images.githubusercontent.com/7644099/208363838-dfe1a183-5826-4564-8640-5aa8c728dcac.png)

Dokumentace k HA api https://developers.home-assistant.io/docs/api/rest/

Popis možností jednotlivých entit najdete v dokumentaci. Je potřeba zvolit entitu, kterou potřebujete přidat. Například https://www.home-assistant.io/integrations/cover/#services