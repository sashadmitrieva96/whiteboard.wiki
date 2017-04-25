A series of programs in whiteboard with the equivalent Javascript underneath for comparison.

#### Whiteboard
```
prime.wb
fun primes = (num):
    Num LARGEST = 100000000000000
    if num < 2 or num > LARGEST:
        throw('Out of range')
    .
    for e in range(2):
        if num mod d == 0:
            return false
        .
    .
    return true
.
```
#### Javascript

```
function isPrime(n) {
    let LARGEST = 1000000000000;
    if (isNaN(n) || n < 2 || n > LARGEST || n % 1 !== 0) {
        throw new Error('Cannot test this for primality');
    }
    if (n % 2 === 0 && n !== 2) {
        return false;
    }
    for (var d = 3; d * d < n; d += 2) {
        if (n % d === 0) {
            return false;
        }
    }
    return true;
}
```
#### Whiteboard
```
life.wb
fun die = (String life):
  return (life +  " is dead").

fun howsLife = (Bool myLife, List shoppingList):
    for(item in shoppingList):
        if (item == potatoes and myLife == true):
            return "Alive"
            .
    .
die("Potato").
```
#### Javascript

```
function die = (var life){
  return life +  " is dead";
}

function howsLife(var myLife, var shoppingList) {
    for(items in shopping){
        if (items == potatoes && myLife == true){
            return "Alive";
        }
    }
die("Potato");
}
```
[return home...](https://github.com/sashadmitrieva96/whiteboard/wiki)