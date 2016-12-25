# Welcome to the simpleFormStorage documentation!

Simple form storage (SFS), is pure javascript library for storage data cross entire domain in cookies. 

Using SFS is simple, you need only call initSFS(expiration time) with param expiration witch determines cookie expiration.
Next step is adding attributes savedata with value 'true' and savedataid with 'id' to html element in your page. Savedataid is use accross
hole domain.

Download library from: [SimpleFormStorage.js](https://github.com/zajicek/simpleFormStorage/blob/master/SimpleFormStorage.js)

## Example 
`<script src="https://raw.githubusercontent.com/zajicek/simpleFormStorage/master/SimpleFormStorage.js">`

`</script>`

`<script>`

`initSFS(3) //form data will be save for next 3 days`

           //feel free to use $(window).load(function() {initSFS(5)}) or $(document).ready... for better controll
`</script>`

`<html>`

  `<input type="number" savedata="true" savedataid="number1" />`

  `<input type="checkbox" savedata="true" savedataid="checkbox1" />`

  `<select type="checkbox" savedata="true" savedataid="select1" >`

    `<option value="1">`

    `<option value="2">`

   `</select>`

`</html>`