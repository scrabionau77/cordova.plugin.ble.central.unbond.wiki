Un fork del plugin cordova.plugin.ble.central, che aggiunge:
* metodo di unbond (android only)
* permessi di geolocalizzazione bluetooth per consentire lo scan dei dispositivi BT in Android 10

## unbond
`ble.unbond(mac, successCallback, errorCallback);`