## Hooks and Actions
Similar to Wordpress, Appuccino is structured using hooks and actions, one particularly common hook that you will come to use is `application/controller` which is called when the application controller has been called. As Appuccino uses Angular.js we can access the scope using this object.

```javascript
/* appuccino/view/source/js/main.js */

if(typeof $appuccino !== 'undefined') {
    $appuccino.action.add('application/controller', function() {
        var $scope = this;
        /* Your code here. */
    });
}
```

|method|parameter|type|default|required|info
|---|---|---|---|---|---|
|.do| `$actionTag` | string ||yes||
|| `$actionCallback`| function||yes||
|| `$actionPriority` | int |20|yes| Ordered *descending* priority |
|.add| `$actionTag` | string ||yes||
|| `$optionalParameters`| object||||

#### Create an Action
Notice that the two actions we create below have different `$actionPriority` values, this will dictate which action is fired first regardless of the order in which they were called.

```javascript
$appuccino.action.add('my/action/test', function() { console.log('World'); }, 20);
$appuccino.action.add('my/action/test', function() { console.log('Hello'); }, 10);
```

#### Calling an Action
```javascript
$appuccino.action.do('my/action/test');
```

```javascript
> Hello
> World
```

#### Available Hooks