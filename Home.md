En primer lugar, fuera de cualquier método, creamos diferentes variables de tipo Double que serán las latitudes y longitudes de nuestras marcas y localizaciones al que le asignaremos valores de las zonas próximas.

OnMapReady(): dentro del OnMapReady creamos la marca de tipo mMap y le damos una visibilidad estándar de false, para que no se muestre. También añadimos las dependencias del gradle con la versión más actualizada posible de las librerías de Google Repository y Google Services, ya que de no actualizar todas nos provocará un fallo de compatibilidad entre versiones.
 
OnRequestPermissionResult(): en este método se solicitan los permisos y, en caso de no ser concedidos, se nos mostrará un toast con el mensaje "Error de permisos"

OnMapClick(): en este método nos devolverá nuestra localización al hacer click sobre el mapa, ademas de llamar a los métodos calcularDistancia() y updateUI().

calcularDistancia(): en este método se calcula por medio de la resta, la distancia entre nuestra localización y la de la marca, y nos indica a que distancia nos encontramos, se multiplica por 1000 para indicarlo en metros, y se pasa a String para poder mostrarlo en un toast. Tras esto, un if comprueba si la distancia es mayor o menor que 20 metros; de serlo, la marca del tesoro se mostrará.

updateUI(): este método solamente recibe nuestra localización por medio del getLatitude() y get Altitude(), además de mostrar un error si no es capaz de conseguirlas.

onConnected(): se piden los permisos una vez más y compara nuestra última localización con la localización actual y la actualiza llamando al método updateUI().

onConnectedFailed(): en este método se introducen las dos comprobaciones de error con Google Services: la interrupción de la conexión con Google Services o la incapacidad de establecer conexión con Google Services.
 
Interfaces implementadas:
public class MapsActivity extends FragmentActivity implements OnMapReadyCallback, GoogleMap.OnMapClickListener, GoogleApiClient.OnConnectionFailedListener, GoogleApiClient.ConnectionCallbacks