```php
Foo::where('active', true)
   ->where('is_admin', false)
   ->where('foo', '=', ‘bar’)
   ->whereIn('id', [1,2,3])->get()
```

***

```php
Foo::where([
    ['is_admin', '=', true],
    ['active', '=', false]
])->get();
```

***
```php
Foo::where('is_admin', true)
    ->where(function($q){
        $q->where('age', '>', 80);
        $q->orWhere('age', '<', 17);
    })->get();

```

***
```php
Foo::where('is_admin', true)
    ->where(function($q){
        $q->where('age', '>', 80);
        $q->orWhere('age', '<', 17);
    })->toSql();

```
