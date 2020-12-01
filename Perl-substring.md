
Perl substring example (substr)
A more specific Perl substring example is shown in the following code, where I extract the $firstname and $lastname strings from the $name string:
```pl
$name = "alvin alexander";
$firstname = substr($name, 0, 5);
$lastname = substr($name, 6, 9);

print "first name: $firstname\n";
print "last name:  $lastname\n";
```