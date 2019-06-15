```JSON
{
        "name": "Old Man",
        "id": "1",
        "level": 0,
        "health": 10,
        "strength": 1,
        "defense": 2,
        "description": "There's an old man here, he's bent over and seems to be upset about something...",
        "intro": {
            "0": {
                "priority": 2,
                "reply": "Hello! I'm so old!",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediate": "0"
                        }
                    }, 
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediate": "1"
                        }
                    }
                ]
            },
            "1": {
                "priority": 1,
                "reply": "Hi there!!! I hope I feel better soon!!",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediate": "3"
                        }
                    },
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediate": "4"
                        }
                    }
                ],
                "reqs": [
                    "player.inventory.keys[6].used === true"
                ]
            }
        },
        "intermediate": {
            "0": {
                "reply": "My back hurts because I'm so OLD!",
                "prompts": [
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediate": "2"
                        }
                    },
                    {
                        "prompt": "Offer him some ALEVE",
                        "progression":{
                            "intermediate": "3"
                        },
                        "reqs": [
                            "player.inventory.keys[6].used === false"
                        ]
                    }
                ]
            },
            "1": {
                "reply": "I don't know! I'm old.",
                "prompts": [
                    {
                        "prompt": "Ask how he is", 
                        "progression":{
                            "intermediate": "1"
                        }
                    }
                ]
            },
            "2": {
                "reply": "Oh wow!!! Thank you so much!!\n\nThe old man puts the ALEVE in his pocket...",
                "prompts": [
                    {
                        "prompt": "Ask how he is",
                        "progression":{
                            "intermediate": "3"
                        }
                    },
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediate": "4"
                        }
                    }
                ],
                "flags": [
                    { 
                        "property": "player.inventory.keys[6].used",
                        "value": true
                    }
                ]
            },
            "3" : {
                "reply": "My back feels better already!!!\n\n...You don't mention that the ALEVE is still in his pocket...",
                "prompts": [
                    {
                        "prompt": "Ask where you are",
                        "progression":{
                            "intermediate": "4"
                        }
                    }
                ]
            },
            "4" : {
                "reply": "We're in a village square you silly goose!!!",
                "prompts": [
                    {
                        "prompt": "Ask how he is", 
                        "progression":{
                            "intermediate": "3"
                        }
                    }
                ]
            }
        },
        "terminal": {
            "0": {
                "priority": 2,
                "reply": "See ya later!"
            },
            "1": {
                "priority": 1,
                "reply": "Goodbye! Thanks again for the ALEVE!",
                "reqs": "player.inventory.keys[6].used"
            }
        }
    }, 
```