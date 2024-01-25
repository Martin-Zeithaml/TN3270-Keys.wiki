# The Key Sequences for TN3270

## Motivation

When working on mainframe environment a lot of commands are being used. Very often these commands are being repeated, some environments has retrieve function or something similar. But what if I need to repeat a series of commands? And hit enter for each command? Or change the name of the dataset for another command? This problem is known and various vendors are using different techniques to achieve this. 

## The Key Sequences

The Zowe TN3270 has implemented this feature as The Key Sequences. You can define the sequence of key strokes:
* Normal keys - 'A', 'B', ...
* Key modifiers - `Ctrl', 'Alt', 'Shift'
* Function keys - `F1`, `F2`, ...
* Combination 
* Prompt - get the value as user's input

## Examples

Let's show couple examples and describe what is going on.

### Simple text

As a `SPUFI` user, you need to type prefix `SYSIBM.SYS` several times when writing your query. Definition for such key sequence could be:
```
{
  "title": "SYSIBM", "description": "TEXT: SYSIBM.SYS",
  "keys":[
    { "normal": "SYSIBM.SYS" }
  ]
}
```
* The `title` is visible on the Key Sequences bar and the `description` is hover help for that menu item.
* Keys - what will be typed on the current cursor position

```
{
   "keySequences":[
     
      {
         "title":"START",
         "description":"ISPF: START new ISPF panel",
         "keys":[
            { "special":"Home" },
            { "normal":"E", "ctrl":"true" },
            { "normal":"START" },
            { "special":"Enter" }
         ]
      },
      {
         "title":"Srchfor",
         "description":"ISPF: srchfor 'string'",
         "keys":[
            { "special":"Home" },
            { "normal":"E", "ctrl":"true" },
            { "normal":"srchfor '"},
            { "prompt":"String to find" },
            { "normal":"'" },
            { "special":"Enter" }
         ]
      }
   ]
}
```