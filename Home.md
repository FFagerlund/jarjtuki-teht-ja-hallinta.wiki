Luo käyttäjänimet

![image](https://user-images.githubusercontent.com/111054156/213389981-a708814b-48ad-4265-93fa-cc88d43fe76a.png)


luo sähköpostit
![image](https://user-images.githubusercontent.com/111054156/213392645-0f60650b-80c9-4cd3-a07d-093a6a0cd90b.png)

kokonimi
![image](https://user-images.githubusercontent.com/111054156/213397295-1b3c3893-a033-4b59-849b-7b0c98363923.png)


```Import-Csv -Path C:\Users\mika.vainio.adm\Documents\NewUsers.csv -Delimiter ";" -Encoding Default Userlist| Out-GridView```


```# määritellään ensimmäinen salasana

$Password = ConvertTo-SecureString -String "Q2werty" -AsPlainText -Force

# Muodostetaan lista lisättävistä käyttäjistä
$Userlist = Import-Csv -Path C:\Users\mika.vainio.adm\Documents\NewUsers.csv -Delimiter ";" -Encoding Default```
