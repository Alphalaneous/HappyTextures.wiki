(For extra help, download the example pack)

Geometry Dash UIs are unable to be modified without separate mods by default. This mod aims to resolve that issue, such that any texture pack can change UI elements easily. 

Within a texture pack, add a `ui` folder, this is where any UI modifications will go.

To help with the UI process, it is recommended to install the **DevTools** mod on Geode.

You can modify a Node by it's class name by naming the json the class name. For example, you can name a file `MenuGameLayer.json` to directly modify every MenuGameLayer. Or you can modify every CCMenuItemSpriteExtra with a `CCMenuItemSpriteExtra.json` file. You do not need the namespace, so cocos2d::CCMenu would just be CCMenu for example. The class name is the first part of each row in DevTools.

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

Every node can have `"children"`, there are four ways of accessing them, either with `"node"` to get them by name, `query` to get them by a node query (will explain later), `"index"` an array of objects to get them by their index in the node tree and optionally by type, and `"all"` which selects all the children to modify. For example:

```json
{
    "children": {
        "node": {
            "example-node": {

            }
        },
        "query": {
            "main-menu > play-button": {
                "attributes": {
                    "..."
                }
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

## Queries

Queries quite simple, two node IDs/class names separated by a space get the child recursively of the former, while separated by `>` gets the child directly. You can use both node IDs or class names. Node IDs are typed normally and class names are inside of square brackets. You can get a class name child by index by adding `:` after the name and then the index number. For example: `main-menu > [CCMenuItemSpriteExtra:1]` will get the 2nd CCMenuItemSpriteExtra of the main-menu node. 

More examples:

`main-menu [CCMenuItemSpriteExtra]` To get the first CCMenuItemSpriteExtra recursively that is a child of main-menu.
`[CCNode] > my-node` to get the child "my-node" from the first CCNode.
`[CCLayer:1] background` to get the "background" node from the 2nd CCLayer.
`button-menu > play-button > [CCSprite]` to get the first CCSprite of the "play-button" of the "button-menu".

## Moving Nodes

The children object also lets yopu pass in a "move" array. This lets you move a node using two queries, the first being the node you wish to move, and the second being the parent you wish to have that node have. Queries in this can have an `{id}` string in them, this references the pack ID, as all nodes created by the pack are prefixed with them. You will want to use this when moving a node to a custom node you made. For example, if I have a pack with an ID "happytextures.example", then the string "{id}/epic-button-menu" would evaluate to "happytextures.example/epic-button-menu". Be careful when moving nodes as some mods may depend on a node being within a certain parent, and can crash if there are dynamic changes that happen after the pack has modified the UI.

**It is best practice to use move in the root of a node so that you can easily grab two separate nodes.**

```json
{
    "children": {
        "move": [
            {
                "node": "bottom-menu > geode.loader/geode-button",
                "parent": "{id}/epic-button-menu",
                "attributes": {
                    "..."
                }
            }
       ]
    }
}
```

## Parent Nodes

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

Rather than chaining parents to get to the root node, you can just use "root"

```json
{
    "children": {
        "node": {
            "example-node":{
                "root": {
                    "attributes":{
                        "..."
                    }
                }
            }
        }
    }
}
```

## Transitions

If you wish for your changes to occur after the scene transition has finished, put everything in an `"after-transition"` object in the json. This object will only work for layers that are children of a scene and will not work for separate node modifying. 

**It is best practice to only handle actions within `"after-transition"` and add to do any other modifications normally.**

For example: 

```json
{
    "after-transition": {
        "attributes": {
            "actions": [
                {
                    "type": "RotateBy",
                    "value": 360,
                    "duration": 0.2
                }
            ]
        }
    }
}
```

## Conditionals

If you wish to make changes under a specific condition, you can use the "if" array. This can contain a list of different statements, which are denoted by a statement string in every object. These statements are powered by **Rift** and the labels later in these docs. 

```json
{
    "if": [
        {
            "statement": "int(node_scale) != 1",
            "attributes" : {
                "..."
            }
        }
    ]
}
```

## Scheduling

If you wish for your changes to be updated on some interval, you can use the schedule object within any node. These also take in an optional "delay" float, which is how many seconds between each interval. A delay of 0 or not including the delay will make it update every frame.

```json
{
    "children": {
        "node": {
            "example": {
                "schedule": {
                    "delay": 1,
                    "attributes": {
                        "text": "Players Destroyed: {players_destroyed_stat}"
                    }
                }
            }
        }
    }
}
```

## Adding Nodes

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

The available types you can add are "CCNode", "CCLayer", "CCLayerColor", "CCSprite", "CCLabelBMFont", "CCMenu", "CCMenuItemSpriteExtra", and "CCScale9Sprite".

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

Setting the Sprite attribute only works if you are selecting a **CCSprite** or a **CCMenuItemSpriteExtra**.

When it comes to using the position attribute, you can change the x and y coordinates, which will place them at those exact coordinates on the screen no matter what, or you can choose a `"relative"` position, which makes x and y modify that. A relative position can be something such as `"center"` to place something directly in the center of the screen, or `"top-right"` to place something at the top right of the screen.

## Full example of a MenuLayer UI modification

```json
{
    "children": {
        "node": {
            "social-media-menu": {
                "attributes": {
                    "visible": false
                }
            },
            "profile-menu": {
                "attributes": {
                    "position": {
                        "anchor": "bottom-left",
                        "x": 140,
                        "y": 50
                    }
                }
            },
            "player-username": {
                "attributes": {
                    "position": {
                        "anchor": "bottom-left",
                        "x": 94,
                        "y": 84
                    }
                }
            },
            "main-menu": {
                "children": {
                    "all":{
                        "attributes": {
                            "actions": [
                                {
                                    "type": "RotateBy",
                                    "repeat": true,
                                    "value": 180,
                                    "duration": 1
                                }
                            ]
                        }
                    }
                }
            },
            "bottom-menu": {
                "attributes": {
                    "layout": {
                        "flip-axis": false,
                        "gap": 0,
                        "axis": "column"
                    },
                    "content-size": {
                        "width": 30,
                        "height": 250
                    },
                    "position": {
                        "anchor": "center-left",
                        "x": 25,
                        "y": -15
                    }
                }
            }
        }
    }
}
```

You can also reference the parent of a node. In the following example, the child accesses the parent node and sets it's scale. It is useful for when you need to modify a parent on a button event.

```json
{
    "children": {
        "node": {
            "main-menu": {
                "parent": {
                    "attributes": {
                        "scale": 1.2
                    }
                }
            }
        }
    }
}
```

## Available Attributes

<table>
<tr>
<td> Attribute </td> <td> Description </td> <td> Example 1 </td> <td> Example 2 </td>
</tr>
<tr>
<td> scale </td>
<td> Set the scale of a node, can either be a number, an object containing x and y scale separately, or an object containing "fit" information (explained later) </td>
<td>
    
```json
"scale": 2
```

</td>

<td>
    
```json
"scale": {
    "x": 2,
    "y": 1.5
}
```

</td>
</tr>

<tr>
<td> rotation </td>
<td> Set the rotation of a node, can either be a number or an object containing x and y rotation separately. </td>
<td>
    
```json
"rotation": 90
```

</td>

<td>
    
```json
"rotation": {
    "x": 90,
    "y": 45
}
```

</td>
</tr>

<tr>
<td> skew </td>
<td> Set the skew of a node, an object containing x and y skew separately. </td>
<td>
    
```json
"skew": {
    "x": 20,
    "y": 10
}
```

</td>

<td>


</td>
</tr>

<tr>
<td> anchor-point </td>
<td> Set the anchor of a node, an object containing x and y, values must be between 0 and 1. </td>
<td>
    
```json
"anchor-point": {
    "x": 0.5,
    "y": 0.5
}
```

</td>

<td>


</td>
</tr>

<tr>
<td> content-size </td>
<td> Set the content size of a node, an object containing width and height. </td>
<td>
    
```json
"content-size": {
    "width": 50,
    "height": 60
}
```

</td>

<td>


</td>
</tr>

<tr>
<td> visible </td>
<td> Set if a node should be visible. </td>
<td>
    
```json
"visible": false
```

</td>

<td>


</td>
</tr>

<tr>
<td> ignore-anchor-pos </td>
<td> Set if a node should ignore the anchor point for it's position. </td>
<td>
    
```json
"ignore-anchor-pos": false
```

</td>

<td>


</td>
</tr>

<tr>
<td> color </td>
<td> Set the color of a node (Only works for some nodes), uses r, g, b values between 0 and 255. Use the text "reset" to reset it back to its initial color (CCMenuItemSpriteExtra).</td>
<td>
    
```json
"color": {
    "r": 128,
    "g": 59,
    "b": 199
}
```

</td>

<td>

```json
"color": "reset"
```


</td>
</tr>

<tr>
<td> opacity </td>
<td> Set the opacity of a node (Only works for some nodes), uses values between 0 and 255. </td>
<td>
    
```json
"opacity": 128
```

</td>

<td>


</td>
</tr>

<tr>
<td> cascade-color </td>
<td> Set whether the node should cascade its color to its children or not </td>

<td>

```json
"cascade-color": true
```

</td>
<td>

</td>
</tr>

<tr>
<td> cascade-opacity </td>
<td> Set whether the node should cascade its opacity to its children or not </td>

<td>

```json
"cascade-opacity": true
```

</td>
<td>

</td>
</tr>


<tr>
<td> sprite </td>
<td> Set the sprite of a node (Only works for CCSprite and CCMenuItemSpriteExtra). You can also randomize the sprite with the random object. Randomized sprites can be handled with 2 modes: "load", which always randomizes when the sprite is created; and "session", which only randomizes it for the session. The "session" mode requires an "id" string, which can be anything, to ensure it grabs the right random sprite for the node. You can choose a path where the sprites will be picked from, or an array of sprites, or both of needed. </td>
<td>
    
```json
"sprite": "path/to/my/sprite.png"
```

</td>

<td>

```json
"sprite": {
    "random": {
        "id": "rand-ht",
        "mode": "load",
        "sprites": [
            "dialogIcon_025.png",
            "dialogIcon_018.png"
        ],
        "path": "test"
    }
}
```

</td>
</tr>

<tr>
<td> sprite-frame </td>
<td> Set the sprite frame of a node, has to be in an existing spritesheet (Only works for CCSprite and CCMenuItemSpriteExtra). </td>
<td>
    
```json
"sprite-frame": "frameName.png"
```

</td>

<td>


</td>
</tr>

<tr>
<td> text </td>
<td> Set the text of a label or button. </td>
<td>
    
```json
"text": "example"
```

</td>

<td>


</td>
</tr>

</tr>

<tr>
<td> scale-multiplier </td>
<td> Set the scale multiplier for when you click on a button. </td>
<td>
    
```json
"scale-multiplier": 1.4
```

</td>

<td>


</td>
</tr>

<tr>
<td> base-scale </td>
<td> Set the base scale of a button (scaling a button returns to this rather than 1 when clicked). </td>
<td>
    
```json
"base-scale": 2
```

</td>

<td>


</td>
</tr>

<tr>
<td> z-order </td>
<td> Set the z order of a node. </td>
<td>
    
```json
"z-order": 2
```

</td>

<td>


</td>
</tr>

<tr>
<td> font </td>
<td> Set the bitmap font of a label or button. </td>
<td>
    
```json
"font": "chatFont.fnt"
```

</td>

<td>


</td>
</tr>

<tr>
<td> blending </td>
<td> Set the blending of a node, see OpenGL documentation for how to use blending modes. </td>
<td>
    
```json
"blending": {
    "source": "GL_ONE_MINUS_SRC_COLOR",
    "destination": "GL_ONE_MINUS_SRC_ALPHA"
}
```

</td>

<td>


</td>
</tr>

<tr>
<td> sound </td>
<td> Set a sound to play on node attribute change. Useful for on-hover and on-click events. </td>
<td>
    
```json
"sound": "effect.ogg"
```

</td>

<td>


</td>
</tr>

<tr>
<td> link </td>
<td> Set a link to open on node attribute change. Useful for on-click events. Can be a URL or link to a "profile" or "level" with the type attribute. </td>
<td>
    
```json
"link": "https://google.com"
```

</td>

<td>

```json
"link": {
    "type": "profile",
    "id": 123456,
}
```

</td>
</tr>

<tr>
<td> position </td>
<td> Set the position of a node, uses x and y coordinates from the bottom left by default, set the anchor position with "anchor". You can choose the relative node using `"relative"` in the anchor object and then using `"to"` to chose the position, the relative nodes are `"parent"` and `"screen"`. Available anchor positions are mentioned later. </td>
<td>
    
```json
"position": {
    "x": 100,
    "y": 150
}
```

</td>

<td>

```json
"position": {
    "x": 30,
    "y": -30,
     "anchor": {
        "to": "top-right",
        "relative": "screen"
    }
}
```

</td>

</tr>

<tr>
<td> layout </td>
<td> Set layout attributes to a node (creates a new layout if the node does not have one already) Available layout attributes are mentioned later.</td>
<td>
    
```json
"layout": {
    "axis": "column",
    "flip-axis": false,
    "flip-cross-axis": false,
    "auto-scale": true,
    "grow-cross-axis": true,
    "allow-cross-axis-overflow": false,
    "gap": 10,
    "axis-alignment": "center",
    "cross=axis-alignment": "start",
    "cross=axis-line-alignment": "end",
    "ignore-invisible": true
}
```

</td>

<td>

</td>
</tr>

<tr>
<td> update-layout </td>
<td> Set if a node should update itself or parent's layout after being modified, values are "self" and "parent". </td>
<td>
    
```json
"update-layout": "self"
```

</td>

<td>

```json
"update-layout": "parent"
```

</td>
</tr>

<tr>
<td> disable-pages </td>
<td> Disable pages on menus if the Pages API mod is enabled. </td>
<td>
    
```json
"disable-pages": true
```

</td>

<td>

</td>

</tr>

<tr>
<td> remove </td>
<td> Marks the element for removal. (Try not to use on vanilla nodes, only custom ones you have made) </td>
<td>
    
```json
"remove": true
```

</td>

<td>

</td>
</tr>

<tr>
<td> actions </td>
<td> Set an array of animation actions that a node will follow when modified. Available actions and action attributes are mentioned later.</td>
<td>
    
```json
"actions": [
    {
        "type": "RotateBy",
        "repeat": true,
        "value": 180,
        "duration": 1
    }
]
```

</td>

<td>

```json
"actions": [
    {
        "type": "Sequence",
        "actions": [
            {
                "type": "RotateBy",
                "value": 360,
                "duration": 1
            },
            {
                "type": "FadeOut",
                "duration": 1
            }
        ]
    }
]
```

</td>
</tr>

<tr>
<td> callback </td>
<td> Calls a button's callback method (predefined list, see the Callbacks section) </td>
<td>
    
```json
"callback": {
    "class": "CreatorLayer",
    "method": "onMyLevels"
}

```

</td>

<td>

</td>
</tr>

</table>

## Scale Fit

You can fit nodes within a certain size by scaling with the fit object. This supports fitting by multiple different factors set in the "relative" string:

- screen
- screen-width
- screen-height
- parent
- parent-width
- parent-height
- size (requires a width and/or height within a separate size object within fit)

There are three modes, fit, fill, and stretch. Fit is the default.

- fit: scales the node to fit the relative area, such that it never is cut off
- fill: scales the node to always fill the relative area, it will overscale and will cut it off
- stretch: scales the x and y of the node to always fill

You can also set a scale multiplier with "multiplier".

Examples:

```json
"scale": {
    "fit": {
        "relative": "screen",
        "mode": "fill",
        "multiplier": 0.9
    }
}
```

```json
"scale": {
    "fit": {
        "relative": "size",
        "mode": "stretch",
        "size": {
            "width": 100,
            "height": 200
        }
    }
}
```

```json
"scale": {
    "fit": {
        "relative": "size",
        "size": {
            "height": 250
        }
    }
}
```

```json
"scale": {
    "fit": {
        "relative": "parent"
    }
}
```

## Button Events

Buttons (CCMenuItemSpriteExtra) can have events that occur when they are clicked, released, activated, hovered, and exited.

These events work just as everything else, within them, you can grab children, add children, and edit attributes. 

```json
{
    "children": {
        "new": [
            {
                "type": "CCMenu",
                "id": "my-very-cool-menu",
                "attributes": {
                    "ignore-anchor-pos": false
                },
                "children": {
                    "new": [
                        {
                            "type": "CCMenuItemSpriteExtra",
                            "id": "my-very-cool-button",
                            "attributes": {
                                "sprite": "happy_textures.png",
                                "position": {
                                    "anchor": "center",
                                    "x": 45,
                                    "y": 0
                                }
                            },
                            "event": {
                                "on-activate": {
                                    "children": {
                                        "new": [
                                            {
                                                "type": "Alert",
                                                "id": "alert-on-activate",
                                                "attributes": {
                                                    "title": "Example Alert",
                                                    "description": "This happened when I activated a button!",
                                                    "button-text": "Yay!",
                                                    "show": true
                                                }
                                            }
                                        ]
                                    }
                                }
                            }
                        }
                    ]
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
                "type": "CCMenu",
                "id": "my-very-cool-menu",
                "attributes": {
                    "ignore-anchor-pos": false
                },
                "children": {
                    "new": [
                        {
                            "type": "CCMenuItemSpriteExtra",
                            "id": "my-very-cool-button",
                            "attributes": {
                                "sprite": "happy_textures.png",
                                "position": {
                                    "anchor": "center",
                                    "x": 45,
                                    "y": 0
                                }
                            },
                            "event": {
                                "on-hover": {
                                    "attributes" : {
                                        "actions": [
                                            {
                                                "type": "RotateBy",
                                                "easing": "ElasicIn",
                                                "value": 180,
                                                "duration": 1
                                            }
                                        ],
                                    }
                                },
                                "on-exit": {
                                    "attributes" : {
                                        "actions": [
                                            {
                                                "type": "RotateBy",
                                                "easing": "ElasicIn",
                                                "value": -180,
                                                "duration": 1
                                            }
                                        ],
                                    }
                                }
                            }
                        }
                    ]
                }
            }
        ]
    }
}
```

You can override vanilla events by adding an override bool and setting it to true:

```json
"event": {
    "on-activate": {
        "override": true,
        "attributes" : {
           
        }
    }
}
```

## Event Types

<table>

<tr>
<td> Event </td> <td> What affects it </td>
</tr>

<tr>
<td>on-click</td>
<td>Clicking on the button</td>
</tr>

<tr>
<td>on-release</td>
<td>Releasing the button</td>
</tr>

<tr>
<td>on-activate</td>
<td>Clicking then releasing the button (how buttons in GD work)</td>
</tr>

<tr>
<td>on-hover</td>
<td>Hovering over a button</td>
</tr>

<tr>
<td>on-exit</td>
<td>No longer hovering over a button</td>
</tr>

</table>

## Anchor Positions

<table>

<tr>
<td> Position </td> <td> Location </td>
</tr>

<tr>
<td> top-left </td>

<td>

```
⬛⬜⬜
⬜⬜⬜
⬜⬜⬜
```

</td>

</tr>

<tr>
<td> top-center </td>

<td>

```
⬜⬛⬜
⬜⬜⬜
⬜⬜⬜
```

</td>

</tr>

<tr>
<td> top-right </td>

<td>

```
⬜⬜⬛
⬜⬜⬜
⬜⬜⬜
```

</td>

</tr>

<tr>
<td> center-left </td>

<td>

```
⬜⬜⬜
⬛⬜⬜
⬜⬜⬜
```

</td>

</tr>

<tr>
<td> center </td>

<td>

```
⬜⬜⬜
⬜⬛⬜
⬜⬜⬜
```

</td>

</tr>

<tr>
<td> center-right </td>

<td>

```
⬜⬜⬜
⬜⬜⬛
⬜⬜⬜
```

</td>

</tr>

<tr>
<td> bottom-left </td>

<td>

```
⬜⬜⬜
⬜⬜⬜
⬛⬜⬜
```

</td>

</tr>

<tr>
<td> bottom-center </td>

<td>

```
⬜⬜⬜
⬜⬜⬜
⬜⬛⬜
```

</td>

</tr>

<tr>
<td> bottom-right </td>

<td>

```
⬜⬜⬜
⬜⬜⬜
⬜⬜⬛
```

</td>

</tr>

</tr>

<tr>
<td> self </td>

<td>
Original Location
</td>

</tr>

</table>

## Layout Attributes

<table>

<tr>
<td> Attribute </td> <td> Values </td>
</tr>

<tr>
<td>axis</td>
<td>

- column
- row

</td>
</tr>

<tr>
<td>alignment</td>
<td>

- start
- center
- end
- even
- between

</td>
</tr>

</table>

## Action Attributes

All Actions have attributes that go along with them, some more than others. The available attributes are `easing`, `easing-rate`, `repeat`, `duration`, `value`.

<table>

<tr>
<td>Attribute</td> <td>Type</td> <td>Example</td> 
</tr>

<tr> 
<td>easing</td> <td> string (See "Action Easing" for types)</td> <td>

```json
"easing": "EaseInOut"
```

</td> 
</tr>

<tr>
<td>easing-rate</td> <td>float</td> <td>

```json
"easing-rate": 2
```

</td> 
</tr>

<tr>
<td>repeat</td> <td>bool or int (true for forever, int for amount of repeats)</td> <td>

```json
"repeat": true
```
or
```json
"repeat": 5
```

</td> 
</tr>

<tr>
<td>duration</td> <td>float</td> <td>

```json
"duration": 5.2
```

</td> 
</tr>

<tr>
<td>value</td> <td>float, or object of "x" and "y", see types below for which is used</td> <td>

```json
"value": {
    "x": 10,
    "y": 20
}
```
or
```json
"value": 5.5
```

</td> 
</tr>

</table>

## Action Types

<table>

<tr>
<td> Attribute </td> <td> Description </td> <td> Has Position Object </td> <td> Has Float Value </td>
</tr>

<tr>
<td>MoveBy</td>
<td>Move the node by a set amount of units</td>
<td>✅</td>
<td>⬜️</td>
</tr>

<tr>
<td>MoveTo</td>
<td>Move the node to a specific position</td>
<td>✅</td>
<td>⬜️</td>
</tr>

<tr>
<td>SkewBy</td>
<td>Skew the node by a set amount of units</td>
<td>✅</td>
<td>⬜️</td>
</tr>

<tr>
<td>SkewTo</td>
<td>Skew the node to a specific point</td>
<td>✅</td>
<td>⬜️</td>
</tr>

<tr>
<td>FadeIn</td>
<td>Fade the node to full opacity</td>
<td>⬜️</td>
<td>⬜️</td>
</tr>

<tr>
<td>FadeOut</td>
<td>Fade the node to zero opacity</td>
<td>⬜️</td>
<td>⬜️</td>
</tr>

<tr>
<td>FadeTo</td>
<td>Fade the node to a specific opacity</td>
<td>⬜️</td>
<td>⬜️</td>
</tr>

<tr>
<td>ScaleBy</td>
<td>Scale the node by a specific scale</td>
<td>⬜️</td>
<td>⬜️</td>
</tr>

<tr>
<td>ScaleTo</td>
<td>Scale the node to a specific scale</td>
<td>✅</td>
<td>✅</td>
</tr>

<tr>
<td>RotateBy</td>
<td>Rotate the node by a specific rotation</td>
<td>✅</td>
<td>✅</td>
</tr>

<tr>
<td>RotateTo</td>
<td>Rotate the node to a specific rotation</td>
<td>✅</td>
<td>✅</td>
</tr>


</table>

Another type of action can contain actions in itself, which are activated in order, this is an example of a sequence action that rotates a node by 180, then back on repeat:

```json
"actions": [
    {
        "type": "Sequence",
        "actions": [
            {
                "type": "RotateBy",
                "easing": "ElasticIn",
                "value": 180,
                "duration": 1
            },
            {
                "type": "RotateBy",
                "easing": "ElasticIn",
                "value": -180,
                "duration": 1
            }
        ],
        "repeat": true
    }
]
```

If you ever want to stop an exisitng action, just create a "Stop" action:

```json

"actions": [
    {
        "type": "Stop",
    }
]
```


## Action Easing

A list of easings provided are as follows:

- EaseInOut
- EaseIn
- EaseOut
- ElasticInOut
- ElasticIn
- ElasticOut
- BounceInOut
- BounceIn
- BounceOut
- ExponentialInOut
- ExponentialIn
- ExponentialOut
- SineInOut
- SineIn
- SineOut
- BackInOut
- BackIn
- BackOut

EaseInOut, EaseIn, and EaseOut require you to set the "easing-rate" parameter. 

For more info on easings, check https://easings.net/

An example of this is:

```json

{
    "type": "MoveBy",
    "value": {
        "x": 20,
        "y": 30
    },
    "easing": "EaseInOut",
    "easing-rate": 2
}
```

## Callbacks

### MenuLayer

- onPlay
- onAchievements
- onCreator
- onDaily
- onGarage
- onMoreGames
- onMyProfile
- onOptions
- onStats
- onQuit

### CreatorLayer

- onAdventureMap
- onChallenge
- onDailyLevel
- onEventLevel
- onFeaturedLevels
- onGauntlets
- onLeaderboards
- onMapPacks
- onMyLevels
- onOnlineLevels
- onPaths
- onSavedLevels
- onSecretVault
- onTopLists
- onTreasureRoom
- onWeeklyLevel

### GJGarageLayer

- onShards
- onShop