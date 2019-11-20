En el método **validarLogin** tenemos las siguientes posibilidades:

<table>
    <tr>
        <td>verificarLongitudUsername</td>
       <td>F</td>
       <td>V</td>
       <td>V</td>
       <td>V</td>
       <td>V</td>
    </tr>
    <tr>
        <td>verificarLongitudPassword</td>
       <td> </td> 
       <td>F</td>
       <td>V</td>
       <td>V</td>
       <td>V</td>
    </tr>
    <tr>
        <td>verificarContrasenia</td>
       <td> </td> 
       <td> </td>
       <td>F</td>
       <td>V</td>
       <td>V</td>
    </tr>
    <tr>
        <td>cuentaExistente</td>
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
       <td>V</td>
    </tr>
</table>

Así que, con base en esta función podemos proponer las siguientes **Pruebas Funcionales**:
<table>
  <tr>
    <td><strong>Prueba</strong></td>
    <td><strong>username</strong></td>
    <td><strong>password</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>1- Test LongitudUsername</td>
    <td>abcdefghijklmnopqrstuvwxyz</td>
    <td>abcdef</td>
    <td>Longitud de username incorrecta</td>
  </tr>
  <tr>
    <td></td>
    <td>use</td>
    <td>abcdef</td>
    <td>Longitud de username incorrecta</td>
  </tr>
  <tr>
    <td>2- Test LongitudPassword</td>
    <td>nicrodriguezval</td>
    <td>123456789abcdef1234</td>
    <td>Longitud de contraseña incorrecta</td>
  </tr>
  <tr>
    <td></td>
    <td>nicrodriguezval</td>
    <td>1234</td>
    <td>Longitud de contraseña incorrecta</td>
  </tr>
  <tr>
    <td>3- Test CuentaExistente</td>
    <td>juanandres</td>
    <td>abcdefg</td>
    <td>Datos incorrectos</td>
  </tr>
  <tr>
    <td></td>
    <td>juangarciau</td>
    <td>wsdreaxf</td>
    <td>Datos incorrectos</td>
  </tr>
  <tr>
    <td>4- Test ContraseniaIncorrecta</td>
    <td>nicrodriguezval</td>
    <td>9382sjjdb</td>
    <td>Contraseña incorrecta</td>
  </tr>
  <tr>
    <td></td>
    <td>juancho01</td>
    <td>dkan20d1</td>
    <td>Contraseña incorrecta</td>
  </tr>
  <tr>
    <td>5- Test AllCorrect</td>
    <td>nicrodriguezval</td>
    <td>123123</td>
    <td>¡Bienvenido, Nicolásl!</td>
  </tr>
  <tr>
    <td></td>
    <td>miapenahu</td>
    <td>Abcd1234</td>
    <td>¡Bienvenido, Miguel!</td>
  </tr>
</table>
