# Routing

Routing refers to the creation of application's endpoints.
You define routings by adding a typescirpt decoration to a class method. There are many decorations corresponding to HTTP methods (POST, GET, etc.)
_For the moment, the only two managed methods are POST and GET. More will be added later._

For example, if you want to add a GET request: 

```typescript
import {VzApified, GET_REST} from 'vz-apified';

class TestApified extends VzApified
{
     @GET_REST('Contatenate two strings')
     public Concatenate(first: string, second: string)
     {
         return Promise.resolve(first+second);
     }
 
}

const test = new TestApified(2010);
test.Start();
```

## Using routers

A router is a good way to keep together multiple requests that are linked by a same theme.
For example, if you are creating an api that manage accounts and actions on devices, you would probably create one server and two routers: one for the accounts and one for the actions on devices.


```typescript
import {VzApified, VzRouter, GET_REST, POST_REST} from 'vz-apified';

class AccountRouter extends VzRouter
{
     constructor()
     {
         super('/account');
     }

     @POST_REST('User login')
     public Login(user: string, password: string)
     {
         [...]
     }

     @POST_REST('User logout')
     public Logout(token: string)
     {
         [...]
     }

     @POST_REST('Edit user settings')
     public EditSettings(token: string, settings: {})
     {
         [...]
     }
}

class DeviceRouter extends VzRouter
{
     constructor()
     {
         super('/device');
     }

     @POST_REST('Turn on device')
     public TurnOn(token: string, deviceid: string)
     {
         [...]
     }

     @POST_REST('Turn off device')
     public TurnOff(token: string, deviceid: string)
     {
         [...]
     }
}

const test = new VzApified(2010);
const acRouter = new AccountRouter();
const dvRouter = new DeviceRouter();
test.AddRouter(acRouter);
test.AddRouter(dvRouter);
test.Start();
```

With this code, you'll have the following possible URI:
* http://localhost:2010/account/login
* http://localhost:2010/account/logout
* http://localhost:2010/account/editsettings
* http://localhost:2010/device/turnon
* http://localhost:2010/device/turnoff

## Route parameters
Route parameters are URL segments used to capture the values specified at their position in the URL. To add a route parameter, you just have to add a second true parameter in the decorator used and a parameter named id in the corresponding method.
 
```typescript
import {VzApified, GET_REST} from 'vz-apified';

class TestApified extends VzApified
{
     @GET_REST('Contatenate two strings', true)
     public Concatenate(first: string, second: string, id: string)
     {
         return Promise.resolve(id + ' : ' + first+second);
     }
 
}

const test = new TestApified(2010);
test.Start();
```

In this example, if you call http://localhost:2010/Concatenate/Titi?first=Test1&second=second, you'll receive the following answer:
```
Titi : Test1second
```
If you need to add more than one route parameters or use another name for your route parameter, you can replace the second decorator method with an array of the parameter's names.
```typescript
import {VzApified, GET_REST} from 'vz-apified';

class TestApified extends VzApified
{
     @GET_REST('Contatenate two strings', ['testId', 'testId2'])
     public Concatenate(first: string, second: string, testId: string, testId2: string)
     {
         return Promise.resolve(testId + ' : ' + testId2);
     }
 
}

const test = new TestApified(2010);
test.Start();
```

If you call http://localhost:2010/Concatenate/Titi/toto?first=Test1&second=second, you'll receive the following answer:
```
Titi : toto
```

Route parameters can be used into the server class (extending VzApified) or in any router.
