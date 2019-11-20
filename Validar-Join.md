En el método **validarJoin** tenemos las siguientes posibilidades:
<table>
  <tr>
    <td>verificarLongitudNombre</td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarLongitudApellido</td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarLongitudUsername</td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>sintaxisUsername</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>equalUsernames</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarEmail</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarArroba</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>equalEmails</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarLongitudPassword</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>equalPassword</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
  </tr>
  <tr>
    <td><strong>Resultado</strong></td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>V</td>
  </tr>
</table>

Así que, con base en esta función podemos proponer las siguientes **Pruebas Funcionales**:
<table>
  <tr>
    <td><strong>Prueba</strong></td>
    <td><strong>nombre</strong></td>
    <td><strong>apellido</strong></td>
    <td><strong>username</strong></td>
    <td><strong>email</strong></td>
    <td><strong>password</strong></td>
    <td><strong>password2</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>1- Test LongitudNombre</td>
    <td>@</td>
    <td>Ramirez</td>
    <td>aramirez</td>
    <td>123abc@gmail.com</td>
    <td>abcdef</td>
    <td>abcdef</td>
    <td>Longitud de nombre incorrecta</td>
  </tr>
  <tr>
    <td></td>
    <td>uwuwewewe onhetwewewe ughewughmen</td>
    <td>osas</td>
    <td>uasdaqe</td>
    <td>akdcnedl@gmail.com</td>
    <td>abcdef</td>
    <td>abcdef</td>
    <td>Longitud de nombre incorrecta</td>
  </tr>
  <tr>
    <td>2- Test LongitudApellido</td>
    <td>Carlos</td>
    <td>B</td>
    <td>carlosb13</td>
    <td>uncorreo@hotmail.com</td>
    <td>12345678</td>
    <td>12345678</td>
    <td>Longitud  de apellido incorrecta</td>
  </tr>
  <tr>
    <td> </td>
    <td>Gloria</td>
    <td>Arietaleanizbeazcoechea</td>
    <td>gloriaa34</td>
    <td>gloriaarieta@outlook.es</td>
    <td>abcdef</td>
    <td>abcdef</td>
    <td>Longitud  de apellido incorrecta</td>
  </tr>
  <tr>
    <td>3- Test LongitudUsername</td>
    <td>Mike</td>
    <td>Johnson</td>
    <td>mik</td>
    <td>mikejson@gmail.com</td>
    <td>abcde</td>
    <td>abcde</td>
    <td>Longitud de username incorrecta</td>
  </tr>
  <tr>
    <td> </td>
    <td>Juan</td>
    <td>García</td>
    <td>juan_garcia_username</td>
    <td>juang435@yahoo.es</td>
    <td>wsdreaxf</td>
    <td>wsdreaxf</td>
    <td>Longitud de username incorrecta</td>
  </tr>
  <tr>
    <td>4- Test SintaxisUsername</td>
    <td>Diego</td>
    <td>Jiménez</td>
    <td>123user</td>
    <td>gdiego@unal.edu.co</td>
    <td>9382sjjdb</td>
    <td>9382sjjdb</td>
    <td>El primer caracter del username no puede ser un número</td>
  </tr>
  <tr>
    <td> </td>
    <td>Mario</td>
    <td>Vélez</td>
    <td>98mario64</td>
    <td>gentoasd@gmail.com</td>
    <td>dkan20d1</td>
    <td>dkan20d1</td>
    <td>El primer caracter del username no puede ser un número</td>
  </tr>
  <tr>
    <td>5- Test EqualUsernames</td>
    <td>Juan</td>
    <td>Pérez</td>
    <td>juancho01</td>
    <td>jiaskfxsd@gmail.com</td>
    <td>23wjx29s</td>
    <td>23wjx29s</td>
    <td>El username ya existe</td>
  </tr>
  <tr>
    <td> </td>
    <td>Bob</td>
    <td>Williams</td>
    <td>nicrodriguezval</td>
    <td>bobwilliams62@gmail.com</td>
    <td>swosn201</td>
    <td>swosn201</td>
    <td>El username ya existe</td>
  </tr>
  <tr>
    <td>6- Test VerificarEmail</td>
    <td>Mary</td>
    <td>Poppins</td>
    <td>marypop</td>
    <td>m</td>
    <td>kdc-qkd3</td>
    <td>kdc-qkd3</td>
    <td>Longitud de email incorrecto</td>
  </tr>
  <tr>
    <td> </td>
    <td>Miguel</td>
    <td>Villanueva</td>
    <td>migvilla</td>
    <td>estecorreoesdemasiadolargo@hotmail.com</td>
    <td>dasce142</td>
    <td>dasce142</td>
    <td>Longitud de email incorrecto</td>
  </tr>
  <tr>
    <td>7- Test VerificarArroba</td>
    <td>Ana</td>
    <td>Suárez</td>
    <td>anasuarez</td>
    <td>esteesuncorreosinlaarroba.com</td>
    <td>dc8iP9vd</td>
    <td>dc8iP9vd</td>
    <td>Email inválido</td>
  </tr>
  <tr>
    <td> </td>
    <td>Joe</td>
    <td>Arroyo</td>
    <td>joestreams</td>
    <td>@alprincipio.hotmail.com</td>
    <td>d82d84</td>
    <td>d82d84</td>
    <td>Email inválido</td>
  </tr>
  <tr>
    <td>8- Test EqualEmails</td>
    <td>Darío</td>
    <td>Gómez</td>
    <td>dario_g69</td>
    <td>miapenahu@unal.edu.co</td>
    <td>s2f49g20s</td>
    <td>s2f49g20s</td>
    <td>El email ya existe</td>
  </tr>
  <tr>
    <td> </td>
    <td>Bruce</td>
    <td>Wayne</td>
    <td>im_not_batman</td>
    <td>juancho@hotmail.com</td>
    <td>1N2M3B4N5</td>
    <td>1N2M3B4N5</td>
    <td>El email ya existe</td>
  </tr>
  <tr>
    <td>9- Test LongitudPassword</td>
    <td>Brayan</td>
    <td>Stiven</td>
    <td>braystiv</td>
    <td>braystiv99@gmail.com</td>
    <td>1ac2</td>
    <td>1ac2</td>
    <td>Longitud de contraseña incorrecta</td>
  </tr>
  <tr>
    <td> </td>
    <td>Gabriel</td>
    <td>Arias</td>
    <td>gab_arias</td>
    <td>gab_arias2@outlook.es</td>
    <td>123456789abcdef123456789</td>
    <td>123456789abcdef123456789</td>
    <td>Longitud de contraseña incorrecta</td>
  </tr>
  <tr>
    <td>10- Test EqualPassword</td>
    <td>Kevin</td>
    <td>Jackson</td>
    <td>val_kevin</td>
    <td>kevjack@unal.edu.co</td>
    <td>abcd1234</td>
    <td>1234abcd</td>
    <td>Las contraseñas no coinciden</td>
  </tr>
  <tr>
    <td> </td>
    <td>Trevor</td>
    <td>Philips</td>
    <td>trev_phil</td>
    <td>trevorp@unal.edu.co</td>
    <td>a1b2c3d4</td>
    <td>aaaaaaaaa</td>
    <td>Las contraseñas no coinciden</td>
  </tr>
  <tr>
    <td>11- TestAllCorrect</td>
    <td>Marcos</td>
    <td>Ayala</td>
    <td>ayalam</td>
    <td>ayalam@unal.edu.co</td>
    <td>wasd1234</td>
    <td>wasd1234</td>
    <td>Registro exitoso</td>
  </tr>
  <tr>
    <td> </td>
    <td>Jesus</td>
    <td>Hernández</td>
    <td>jesusher77</td>
    <td>jesusher77@gmail.com</td>
    <td>strong-pass</td>
    <td>strong-pass</td>
    <td>Registro exitoso</td>
  </tr>
</table>