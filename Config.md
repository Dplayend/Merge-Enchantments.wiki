The config file is `merge_enchantments-common.json` you will found it in the config folder in your .minecraft, below this you can see what do the values of the list

```json
{
  "combineEnchantments": false,
  "blackList": []
}
```

## combineEnchantments
```json
"combineEnchantments": false
```
When it's true you can combine all enchantment in all items. For example you can make a grass block with enchantments, even a cake

https://github.com/user-attachments/assets/fb5ba1f6-7067-4bbf-a4e7-710041237512

## blackList
```json
"blackList": []
```

With the blackList you can exclude some enchantments with others, some like the exeptions for the vanilla enchants. To add a exeption you have to put `Enchantment=Enchantment`. For example I put that you cant combine `Unbreaking` and `Mending` the config file has to be like this. NOTE: this option will not work if `combineEnchantments` is true.
```json
{
"blackList": [
  "minecraft:unbreaking=minecraft:mending"
]
```

https://github.com/user-attachments/assets/c0b99669-7c5a-4d7c-a79a-021bb82f6a13

