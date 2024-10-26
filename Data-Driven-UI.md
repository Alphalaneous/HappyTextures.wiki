(For extra help, download the example pack)

Geometry Dash UIs are unable to be modified without separate mods by default. This mod aims to resolve that issue, such that any texture pack can change UI elements easily. 

Within a texture pack, add a `ui` folder, this is where any UI modifications will go.

To help with the UI process, it is recommended to install the **DevTools** mod on Geode.

(Almost) every page on GD has an ID, you will want to create a JSON file with the format `ID.json` inside the ui folder to begin (if an ID contains a forward slash (`/`), replace it with a dollar sign (`$`) in the filename). Within DevTools, you can find this ID by going to the **Tree** tab, clicking on the CCScene dropdown to view the rest of the elements, and looking at IDs of the elements, in quotes, on that scene. For example, `MenuLayer.json` will be found on the main menu, which will be used as an example throughout the rest of this.

You can expand these elements in DevTools to find what you may want to modify. Example below

```
▼ [0] cocos2d::CCScene <1>
   ▼ [0] MenuLayer "MenuLayer" <13>
      🞂 [0] MenuGameLayer "main-menu-bg" <17>
      ▼ [1] cocos2d::CCMenu "main-menu" <3>
         🞂 [0] CCMenuItemSpriteExtra "icon-kit-button" <1>
         🞂 [1] CCMenuItemSpriteExtra "play-button" <1>
         🞂 [2] CCMenuItemSpriteExtra "editor-button" <1>
      🞂 [2] cocos2d::CCMenu "bottom-menu" <8>
      ...
```

Every node can have `"children"`, there are three ways of accessing them, either with `"node"` to get them by name, `"index"` an array of objects to get them by their index in the node tree and optionally by type, and `"all"` which selects all the children to modify. For example:

```json
{
    "children": {
        "node": {
            "example-node":{

            }
        },
        "index": [
            {
                "type": "CCSprite",
                "index": 0,
                "attributes": {
                    "..."
                }
            }
        ],
        "all": {

        }
    }
}
```

You can also get the parent from a child:

```json
{
    "children": {
        "node": {
            "example-node":{
                "parent": {
                    "attributes":{
                        "..."
                    }
                }
            }
        }
    }
}
```

If you wish to add new nodes, you can add "new" to the children object, this contains an array of new nodes you want to add. You must specify a "type" and "id" value to each object. The type is the type of element you want to add, and the ID is the internal name you want to give the node (in case any other packs need to grab your node or you need to reference it in the future). 

```json
{
    "children": {
        "new": [
            {
                "type": "CCSprite",
                "id": "my-new-sprite",
                "attributes": {
                    "sprite": "happy-sprite.png",
                    "scale": 2
                }
            }
        ]
    }
}
```

The available types you can add are "CCSprite", "CCLabelBMFont", "CCMenu", "CCLayerColor", "CCMenuItemSpriteExtra", and "CCScale9Sprite".

Note that "CCMenuItemSpriteExtra" must be a child of a "CCMenu" to be clickable.

You can also create alerts and popups using this. Alerts require a "title" and "description" attribute. Popups are a blank slate and open like an alert, and you are required to add elements to it yourself. You can set a popup sprite, size, and title optionally. The sprite should be a scale 9 sprite such as "GJ_square01.png". When an alert or popup is created, they will only show on screen if you set "show" to true. It is best to throw these under a button's event to prevent annoying popups from opening whenever you switch scenes or when another popup appears.

Alerts optionally have the ability for you to change the "button-text" attribute, which changes it from the word "Okay" to whatever you specify. 

```json
{
    "children": {
        "new": [
            {
                "type": "Alert",
                "id": "my-new-alert",
                "attributes": {
                    "title": "Very Cool Alert",
                    "description": "This is a very cool alert!",
                    "button-text": "YAY!",
                    "show": true
                }
            }
        ]
    }
}
```


```json
{
    "children": {
        "new": [
            {
                "type": "Popup",
                "id": "my-new-popup",
                "attributes": {
                    "sprite": "GJ_square02.png",
                    "popup-size": {
                        "width": 200,
                        "height": 200
                    },
                    "title": "Very Cool Popup"
                }
            }
        ]
    }
}
```

Within MenuLayer, we can see there is a menu, the main menu, which has three buttons. Any or all of these buttons can be modified within that MenuLayer.json file. We would first want to get the main menu by grabbing the children of the MenuLayer, and finding the `"main-menu"` ID:

```json
{
    "children": {
        "node": {
            "main-menu":{
                "..."
            }
        }
    }
}
```

Let's say we want to edit the play button, and scale it to twice it's original size, we would get the `"play-button"` child of the main-menu and then edit it's `"attributes"`:

```json
{
    "children": {
        "node": {
            "main-menu": {
                "children": {
                    "node":{
                        "play-button": {
                            "attributes": {
                                "scale": 2
                            }
                        }
                    }
                }
            }
        }
    }
}
```

There are a lot of attributes you can use, and they will be listed at the end of this page. 

Some attributes only work if you are selecting a **CCSprite** or a **CCMenuItemSpriteExtra**. These attributes are `"sprite"` and `"sprite-frame"` which take in any image or a frame of an existing spritesheet. 

When it comes to using the position attribute, you can change the x and y coordinates, which will place them at those exact coordinates on the screen no matter what, or you can choose a `"relative"` position, which makes x and y modifiy that. A relative position can be something such as `"center"` to place something directly in the center of the screen, or `"top-right"` to place something at the top right of the screen.