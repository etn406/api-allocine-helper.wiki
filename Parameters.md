When you use a method of data recovery, most query presets can be passed as parameters to this method.  
However if you prefer to change these presets before using the method and without using variables, or other presets that can not be passed in the method, you can use the following methods:

Methods
=======

`AlloHelper::set( array $presets )`
----------------------------------------------
Add/modify presets whose each pair name/value correspond to the pair key/value of the array `$presets`.  
Return `$this` (the AlloHelper object).

`AlloHelper::set( string $name, array|int|string $value )`
----------------------------------------------
Add/modify preset `$name` with the value `$value`.
If `$value` is an array, in the URL, their values are join with a comma (`,`).  
Return `$this` (the AlloHelper object).

`AlloHelper::getPresets( [$preset] )`
----------------------------------------------
Return the value of a preset if there is `$preset`, else all presets in an array.  
Return null if the preset `$preset` does not exist.

`AlloHelper::clearPresets( )`
----------------------------------------------
Remove all presets. Presets are not clear after a request.  
Return `$this` (the AlloHelper object).

`AlloHelper::clearPresets( string $preset )`
----------------------------------------------
Remove preset whose the name is `$preset`.  
Return `$this` (the AlloHelper object).

`AlloHelper::clearPresets( array $presets [, bool $inverse = false] )`
----------------------------------------------
If `$inverse` is false, remove all presets whose names are in the array `$presets`.  
Else if `$inverse` is true, remove all presets except those whose names are in the array `$presets`.  
Return `$this` (the AlloHelper object).

Examples
========
```
<?php
    // Include API Allociné Helper
    require_once "./api-allocine-helper.php";
    
    // Creat the object
    $helper = new AlloHelper;
    
    // Some presets
    $presets = array(
        'q' => "Hello",
        'count' => 12,
        'filter' => array('movie', 'tvseries'),
        'foo' => 'bar'
    );
    
    // Add presets
    $helper->set($presets);
    
    // Modify one preset
    $helper->set('q', "World");
   
    // Remove a preset
    $helper->clearPresets('foo');
    
    // Print presets array
    print_r( $helper->getPresets() );
?> 
```