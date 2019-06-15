# NPC Dialogue tutorial
So NPCs have a couple of neat things going on, although their structure might feel confusing at first, it's not hard to grock.

For the rest of this explanation, we'll use this Old Man json object as our well fleshed example:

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

# The first thing to understand is that the NPC dialog is based on the general theory of a state machine. There are 3 types of dialogues:

- intros – the only allowable dialogue options for npc talk initiation, and the player cannot return to them without restarting npc dialogue completely. They have a priority field to determine which is shown if a player meets requirements for multiple ones.
- intermediates – reachable at any point in a conversation, assuming requirements and proper dialogue tree traversal
- terminals – sent when a player chooses a terminal option of dialogue, or universally sent when the player uses the leave subcommand
