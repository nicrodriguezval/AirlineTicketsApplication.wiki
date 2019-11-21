En el método **validarPagoTarjeta** tenemos las siguientes posibilidades:

<table>
  <tr>
    <td>verificarNombreBanco</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarMarcaInternacional</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarNombreTitular</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaTitular</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarNumeroTarjeta</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaTarjeta</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarReserva</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarMesExpiracion</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaMesExpiracion</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarAñoExpiracion</td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaAñoExpiracion</td>
    <td> </td>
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
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarNumeroSeguridad</td>
    <td> </td>
    <td> </td>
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
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarTarjeta</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>validarCompra</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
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
    <td><strong>Id</strong></td>
    <td><strong>Nombre banco</strong></td>
    <td><strong>Marca Internacional</strong></td>
    <td><strong>Nombre titular</strong></td>
    <td><strong>Número</strong></td>
    <td><strong>Mes</strong></td>
    <td><strong>Año</strong></td>
    <td><strong>Número Seguridad</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>1- Test NombreBanco</td>
    <td>1</td>
    <td>-Seleccione una opción-</td>
    <td>AMERICAN EXPRESS</td>
    <td>David</td>
    <td>1234567890123456</td>
    <td>11</td>
    <td>09</td>
    <td>155</td>
    <td>Por favor seleccione un banco verificado</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>-Seleccione una opción-</td>
    <td>MASTERCARD</td>
    <td>Michael</td>
    <td>2938501927592648</td>
    <td>12</td>
    <td>88</td>
    <td>192</td>
    <td>Por favor seleccione un banco verificado</td>
  </tr>
  <tr>
    <td>2- Test MarcaInternacional</td>
    <td>1</td>
    <td>Banco Popular</td>
    <td>-Seleccione una opción-</td>
    <td>Diego</td>
    <td>9988776655443322</td>
    <td>01</td>
    <td>17</td>
    <td>163</td>
    <td>Por favor ingrese una de las marcas de tarjeta registradas</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>AV Villas</td>
    <td>-Seleccione una opción-</td>
    <td>Karen</td>
    <td>1324354657687980</td>
    <td>11</td>
    <td>23</td>
    <td>394</td>
    <td>Por favor ingrese una de las marcas de tarjeta registradas</td>
  </tr>
  <tr>
    <td>3- Test NombreTitular</td>
    <td>1</td>
    <td>AV Villas</td>
    <td>DINERS CLUB</td>
    <td>6</td>
    <td>3827564817263458</td>
    <td>04</td>
    <td>27</td>
    <td>1068</td>
    <td>Longitud del nombre del titular incorrecta</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Bancolombia</td>
    <td>VISA</td>
    <td>Adolph Blaine Charles David Earl Frederick Gerald Hubert Irvin</td>
    <td>3827145809506830</td>
    <td>09</td>
    <td>44</td>
    <td>192</td>
    <td>Longitud del nombre del titular incorrecta</td>
  </tr>
  <tr>
    <td>3- Test ExistenciaTitular</td>
    <td>1</td>
    <td>BBVA</td>
    <td>VISA</td>
    <td>Luis Alberto</td>
    <td>1192662883726048</td>
    <td>07</td>
    <td>27</td>
    <td>111111</td>
    <td>La persona ingresada no es un titular activo</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>Banco Popular</td>
    <td>AMERICAN EXPRESS</td>
    <td>Alan Brito Delgado</td>
    <td>7911202484660289</td>
    <td>05</td>
    <td>89</td>
    <td>1234</td>
    <td>La persona ingresada no es un titular activo</td>
  </tr>
  <tr>
    <td>4- Test VerificarNumeroTarjeta</td>
    <td>3</td>
    <td>Bancolombia</td>
    <td>VISA</td>
    <td>Fernando Salazar</td>
    <td>1234</td>
    <td>07</td>
    <td>22</td>
    <td>137</td>
    <td>Longitud del número de la tarjeta incorrecta</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>AV Villas</td>
    <td>MASTERCARD</td>
    <td>Juan Alberto</td>
    <td>123098</td>
    <td>12</td>
    <td>12</td>
    <td>777</td>
    <td>Longitud del número de la tarjeta incorrecta</td>
  </tr>
  <tr>
    <td>5- Test VerificarExistenciaTarjeta</td>
    <td>1</td>
    <td>Banco Popular</td>
    <td>AMERICAN EXPRESS</td>
    <td>Juan Alberto</td>
    <td>0000000000000000</td>
    <td>12</td>
    <td>88</td>
    <td>395u</td>
    <td>La tarjeta de crédito no se encuentra registrada</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>BBVA</td>
    <td>VISA</td>
    <td>Miguel</td>
    <td>9999999999999999</td>
    <td>02</td>
    <td>77</td>
    <td>1048</td>
    <td>La tarjeta de crédito no se encuentra registrada</td>
  </tr>
  <tr>
    <td>6- Test VerificarMesExpiracion</td>
    <td>2</td>
    <td>Banco Popular</td>
    <td>AMERICAN EXPRESS</td>
    <td>José Miguel</td>
    <td>4545457878121223</td>
    <td>ax78</td>
    <td>99</td>
    <td>283</td>
    <td>El mes ingresado no es válido</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Bancolombia</td>
    <td>VISA</td>
    <td>Fernando Salazar</td>
    <td>1234567890456789</td>    
    <td>9999</td>
    <td>25</td>
    <td>101</td>
    <td>El mes ingresado no es válido</td>
  </tr>
  <tr>
    <td>7- Test ExistenciaMesExpiracion</td>
    <td>1</td>
    <td>Bancolombia</td>
    <td>DINERS CLUB</td>
    <td>Nicolás</td>
    <td>1234567891234567</td>
    <td>02</td>
    <td>23</td>
    <td>104</td>
    <td>El mes ingresado no coincide con los datos registrados</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>BBVA</td>
    <td>VISA</td>
    <td>Miguel</td>
    <td>1234567890123456</td>
    <td>07</td>
    <td>23</td>
    <td>105</td>
    <td>El mes ingresado no coincide con los datos registrados</td>
  </tr>
  <tr>
    <td>8- Test VerificarAñoExpiracion</td>
    <td>1</td>
    <td>AV Villas</td>
    <td>MASTERCARD</td>
    <td>Juan Alberto</td>
    <td>1234567890456789</td>
    <td>03</td>
    <td>777</td>
    <td>101</td>
    <td>El año ingresado no es válido</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Bancolombia</td>
    <td>DINERS CLUB</td>
    <td>Nicolás</td>
    <td>1234567891234567</td>
    <td>01</td>
    <td>ffffff</td>
    <td>108</td>
    <td>El año ingresado no es válido</td>
  </tr>
  <tr>
    <td>9- Test VerificarExistenciaAñoExpiracion</td>
    <td>1</td>
    <td>Bancolombia</td>
    <td>VISA</td>
    <td>Fernando Salazar</td>
    <td>1234567890456789</td>
    <td>01</td>
    <td>26</td>
    <td>101</td>
    <td>El año ingresado no coincide con los datos registrados</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>Bancolombia</td>
    <td>VISA</td>
    <td>Fernando Salazar</td>
    <td>1234567890456789</td>
    <td>01</td>
    <td>17</td>
    <td>101</td>
    <td>El año ingresado no coincide con los datos registrados</td>
  </tr>
  <tr>
    <td>10- Test VerificarNumeroSeguridad</td>
    <td>1</td>
    <td>Bancolombia</td>
    <td>DINERS CLUB</td>
    <td>Nicolás</td>
    <td>1234567891234567</td>
    <td>01</td>
    <td>23</td>
    <td>114</td>
    <td>El número de seguridad es incorrecto</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>AV Villas</td>
    <td>MASTERCARD</td>
    <td>Juan Alberto</td>
    <td>1234567890456789</td>
    <td>03</td>
    <td>23</td>
    <td>102313</td>
    <td>El número de seguridad es incorrecto</td>
  </tr>
  <tr>
    <td>11- Test VerificarTarjeta</td>
    <td>3</td>
    <td>BBVA ES UN BANCO</td>
    <td>VISA</td>
    <td>Miguel</td>
    <td>1234567890123456</td>
    <td>01</td>
    <td>23</td>
    <td>105</td>
    <td>La tarjeta de crédito no existe</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>AV Villas</td>
    <td>MASTERCARD Y AMERICAN EXPRESS</td>
    <td>Juan Alberto</td>
    <td>1234567890456789</td>
    <td>03</td>
    <td>23</td>
    <td>102</td>
    <td>La tarjeta de crédito no existe</td>
  </tr>
  <tr>
    <td>12- Test ValidarCompra</td>
    <td>2</td>
    <td>AV Villas</td>
    <td>MASTERCARD</td>
    <td>Juan Alberto</td>
    <td>1234567891234567</td>
    <td>03</td>
    <td>23</td>
    <td>102</td>
    <td>No hay cupo suficiente en la tarjeta para realizar el pago</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>AV Villas</td>
    <td>MASTERCARD</td>
    <td>Juan Alberto</td>
    <td>1234567891234567</td>
    <td>03</td>
    <td>23</td>
    <td>102</td>
    <td>No hay cupo suficiente en la tarjeta para realizar el pago</td>
  </tr>
  <tr>
    <td>13- Test AllCorrect</td>
    <td>1</td>
    <td>AV Villas</td>
    <td>MASTERCARD</td>
    <td>Juan Alberto</td>
    <td>1234567891234567</td>
    <td>03</td>
    <td>23</td>
    <td>102</td>
    <td>Todo correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>Bancolombia</td>
    <td>VISA</td>
    <td>Fernando Salazar</td>
    <td>1234567890456789</td>
    <td>01</td>
    <td>25</td>
    <td>101</td>
    <td>Todo correcto</td>
  </tr>
</table>
