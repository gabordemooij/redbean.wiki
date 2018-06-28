Assume we have a table "users" and table "page" and want to save who created it and who made the last edit

### Initialise R::
```
if(!R::testConnection()){
    $aliases = array();
    $aliases[] = array('editedfrom'=> 'users');
    $aliases[] = array('createdfrom'=> 'users');
    R::aliases($aliases);
    R::setup("mysql:host=".$hostname.";dbname=".$database,$username,$password);
    if(ENVIRONMENT === 'development'){
        R::debug( TRUE, 3 );
    }
}
```

Aside from the usual init, we also called `R::aliases` that practically "translates" the relations

### So now you can have this code on the "add page"
```
$page = R::dispense('page');
....
$page->createdtime = date('Y-m-d H:i:s')
$page->createdfrom = R::load('users',$users_id);
$id = R::store($page);
```


Or if you have already have the user_id you don’t even need to load the user!

Using this trick will save you a database query, but you have to make sure the data is correct, eg. loading it from a session variable

```
$page = R::dispense('page');
....
$page->createdtime = date('Y-m-d H:i:s')
$page->createdfrom_id = $users_id;
$id = R::store($page);
```

### On the edit Page
```
$page = R::load('page',$page_id);
...
$page->editedtime = date('Y-m-d H:i:s');
$page->editedfrom_id = $users_id;
$id = R::store($page);
```