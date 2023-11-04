When the profanity filter is set to true, the bot runs a check against a list of common profane words. This works as the bot's last line of defense for preventing words you would not like the user to say to the bot. In the following script below, you can change **doFilter **to _False _or _True_ to toggle this behavior:
```python
        pfilter = profanityfilter.ProfanityFilter()
        doFilter = True # Should the profanity filter run?
        . . .

        if doFilter and pfilter.isProfane(message.content):
            # This only runs if Filter is true
            print("Filter went off by "+message.author.name+": "+message.content) #Log the user and message that triggered the profanity filter
            return
```