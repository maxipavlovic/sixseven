# Six Seven - Alexa Skill

> "Alexa, open six seven"
> "Six Seven ... Six Seven ... Six Seven"

Your child won't stop saying it. Now Alexa won't either.

## What is this?

[Six Seven](https://www.cnn.com/2025/10/18/us/6-7-meme-slang-explained-cec) is the viral meme that took over every school hallway, lunch table, and family dinner in 2025. It means nothing. It means everything. Dictionary.com named it word of the year.

This Alexa skill does exactly one thing: when you say "six seven", Alexa says "Six Seven" back. Between 1 and 5 times. Randomly. Because why not.

That's it. That's the skill.

## Usage

| You say | Alexa says |
|---|---|
| "Alexa, open six seven" | "Six Seven" |
| "Alexa, launch six seven" | "Six Seven ... Six Seven ... Six Seven" |
| "Alexa, start six seven" | "Six Seven ... Six Seven" |
| Literally anything else inside the skill | "Six Seven" |
| "Help" | "Just say six seven!" |

Every response is a surprise. Will she say it once? Five times? Nobody knows. Not even Alexa.

## Setup

### Prerequisites

- An [Amazon Developer Account](https://developer.amazon.com) (free)
- An Echo device or the Alexa simulator

### Deploy (5 minutes)

1. Go to the [Alexa Developer Console](https://developer.amazon.com/alexa/console)
2. **Create Skill** > name it "Six Seven" > **Custom** model > **Alexa-hosted (Python)** > **Start from Scratch**
3. **Build** tab > **JSON Editor** > paste `skill-package/interactionModels/custom/en-US.json` > **Save** > **Build Model**
4. For Spanish: switch locale in JSON Editor dropdown, paste `skill-package/interactionModels/custom/es-ES.json` > **Save** > **Build Model**
5. **Code** tab > replace `lambda_function.py` with `lambda/lambda_function.py` from this repo > **Save** > **Deploy**
6. **Test** tab > set to **Development** > type "open six seven"
7. The skill is now live on every Echo linked to your Amazon account

## Project Structure

```
sixseven/
├── lambda/
│   ├── lambda_function.py          # The brains (all 3 of them)
│   └── requirements.txt            # ask-sdk-core
└── skill-package/
    ├── skill.json                   # Skill manifest
    └── interactionModels/
        └── custom/
            ├── en-US.json           # English interaction model
            └── es-ES.json           # Spanish interaction model
```

## FAQ

**Q: What does Six Seven mean?**
A: Six Seven.

**Q: But what does it *actually* mean?**
A: It originated from "Doot Doot (6 7)" by Philly rapper Skrilla and possibly references Chicago's 67th Street. But mostly it's just a vibe.

**Q: Why does Alexa say it a random number of times?**
A: Because one Six Seven is never enough, but six would be too many.

**Q: My kid won't stop asking Alexa to say Six Seven.**
A: That's not a question. But you're welcome.

**Q: Is this the peak of software engineering?**
A: Six Seven.

## License

MIT - Do whatever you want. Six Seven.
