# Navbar

Centralized navbar for any project.

> `<StatusBar translucent backgroundColor="rgba(0,0,0,0.33)" />`  is mandatory for this.

### Prop List

>> title: String
>> left: Object 
>> right: Object
>> theme: Object

```
left: {
  name: String // Ionicon name for the Icon
  action: Function // onPress handle for the left button 
}
```

```
right: {
  name: String // Ionicon name for the Icon
  action: Function // onPress handle for the right button 
}
```

```
theme: {
  navColor: String // Color of the Title and Icons
  primary: String // background Color for the navbar 
}
```
