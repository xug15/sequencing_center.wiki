
Perl substring example (substr)
A more specific Perl substring example is shown in the following code, where I extract the $firstname and $lastname strings from the $name string:
```pl
$name = "alvin alexander";
$firstname = substr($name, 0, 5);
$lastname = substr($name, 6, 9);

print "first name: $firstname\n";
print "last name:  $lastname\n";
```

```pl
my $str1 = "1,2,3,4,5,6,7,8,9,0";
my @array = split(/,/,$str1);
print "@array\n";
my $str2 = join('-',@array);
print "$str2\n";
```