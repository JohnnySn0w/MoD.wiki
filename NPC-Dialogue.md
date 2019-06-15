# NPC Dialogue tutorial
So NPCs have a couple of neat things going on, although their structure might feel confusing at first, it's not hard to grock. It's also very crucial, for anyone looking to host their own game module, to understand how this system funcitons.

For the rest of this explanation, we'll use this Old Man json object file (see attached) as our well fleshed example.

### The first thing to understand is that the NPC dialog is based on the general theory of a state machine.

There are 3 types of dialogues:

- **intros** –(start state)– The only allowable dialogue options for npc talk initiation, and the player cannot return to them without restarting npc dialogue completely. They have a priority field to determine which is shown if a player meets requirements for multiple ones.
- **intermediates** –(transitional-type state)– Reachable at any point in a conversation, assuming requirements and proper dialogue tree traversal. Of the 3 types, they do not use a priority field, as the choice is determined by the user manually.
- **terminals** –(end state)– Sent when a player chooses a terminal option of dialogue, or universally sent when the player uses the leave subcommand. The specific terminal option is automatically determined similar to the intros, although it is possible to call a specific terminal in dialogue.

## So how do intros and terminals work?

```JSON
"0": {
                "priority": "1",
                "reply": "\"Hello! I'm so old!\"",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediates": "0"
                        }
                    }, 
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "1"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "0"
                        }
                    }
                ]
            },
            "1": {
                "priority": "2",
                "reply": "\"Hi there!!! I hope I feel better soon!!\"",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediates": "3"
                        }
                    },
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "4"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        }
                    }
                ],
                "reqs": [
                    "this.state.player.inventory.keys[6].used === true"
                ]
            }
        },
```

Above we see a snippet of the Old Man's structure: his intro options.
There are 2 of them, labelled `"0"` and `"1"`. Note that only the second intro has a `"reqs"` field (short for requirements). This means that the other field is implicitly the default. If you note the priority fields, a higher integer will result in higher priority, so the highest priority option will be the one used, but in cases like this one, only if a player first meets the `"reqs"` for it.

It is also worth noting that terminal states do *not* have any `"prompts"`. This is naturally due to their nature as endpoints in a conversation. 



```JSON
"2": {
                "reply": "\"Oh wow!!! Thank you so much!!\"\n\nThe old man puts the ALEVE in his pocket...",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediates": "3"
                        }
                    },
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "4"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        }
                    }
                ],
                "flags": [
                    { 
                        "property": "this.state.player.inventory.keys[6].used = true"
                    }
                ]
            },
            "3" : {
                "reply": "\"My back feels better already!!!\"\n\n...You don't mention that the ALEVE is still in his pocket...",
                "prompts": [
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "4"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        },
                        "reqs": [
                            "this.state.player.inventory.keys[6].used"
                        ]
                    }
                ]
            },
```


## So how do intermediates work?

Intermediates do not use `"priority"`, and will always need to have at least one state that they trigger, otherwise it's awkward to the user (although maybe you want that). Also of note 

However, just like intros and terminals, they may have `"reqs"` and/or `"flags"` associated with them.



```JSON
[
    {
        "name": "Old Man",
        "id": "1",
        "emoji": "older_man",
        "description": "There's an old man here, he's bent over and seems to be upset about something...",
        "intros": {
            "0": {
                "priority": "1",
                "reply": "\"Hello! I'm so old!\"",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediates": "0"
                        }
                    }, 
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "1"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "0"
                        }
                    }
                ]
            },
            "1": {
                "priority": "2",
                "reply": "\"Hi there!!! I hope I feel better soon!!\"",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediates": "3"
                        }
                    },
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "4"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        }
                    }
                ],
                "reqs": [
                    "this.state.player.inventory.keys[6].used === true"
                ]
            }
        },
        "intermediates": {
            "0": {
                "reply": "\"My back hurts because I'm so OLD!\"",
                "prompts": [
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "1"
                        }
                    },
                    {
                        "prompt": "Offer him some ALEVE",
                        "progression":{
                            "intermediates": "2"
                        },
                        "reqs": [
                            "this.state.player.inventory.keys[6].used === false"
                        ]
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "0"
                        }
                    }
                ]
            },
            "1": {
                "reply": "\"I don't know! I'm old.\"",
                "prompts": [
                    {
                        "prompt": "Ask how he is", 
                        "progression":{
                            "intermediates": "0"
                        }
                    },
                    {
                        "prompt": "Offer him some ALEVE",
                        "progression":{
                            "intermediates": "2"
                        },
                        "reqs": [
                            "this.state.player.inventory.keys[6].used === false"
                        ]
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "0"
                        }
                    }
                ]
            },
            "2": {
                "reply": "\"Oh wow!!! Thank you so much!!\"\n\nThe old man puts the ALEVE in his pocket...",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediates": "3"
                        }
                    },
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "4"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        }
                    }
                ],
                "flags": [
                    { 
                        "property": "this.state.player.inventory.keys[6].used = true"
                    }
                ]
            },
            "3" : {
                "reply": "\"My back feels better already!!!\"\n\n...You don't mention that the ALEVE is still in his pocket...",
                "prompts": [
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediates": "4"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        },
                        "reqs": [
                            "this.state.player.inventory.keys[6].used"
                        ]
                    }
                ]
            },
            "4" : {
                "reply": "\"We're in a village square you silly goose!!!\"",
                "prompts": [
                    {
                        "prompt": "Ask how he is", 
                        "progression":{
                            "intermediates": "3"
                        }
                    },
                    {
                        "prompt": "Say Goodbye", 
                        "progression":{
                            "terminals": "1"
                        },
                        "reqs": [
                            "this.state.player.inventory.keys[6].used"
                        ]
                    }
                ]
            }
        },
        "terminals": {
            "0": {
                "priority": "1",
                "reply": "\"See ya later!\""
            },
            "1": {
                "priority": "2",
                "reply": "\"Goodbye! Thanks again for the ALEVE!\"",
                "reqs": [
                    "this.state.player.inventory.keys[6].used"
                ]
            }
        }
    }
] 
```


