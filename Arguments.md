## Usage
```
@bot.argument( name, type=str, default=None )
```
```
@bot.argument("name")
@bot.argument("text+")
@bot.argument("[count]", int, 10)
@bot.argument("member", discord.Member)
@bot.argument("member", discord.Member, "author")
```
### (delete-pinned) - Flag without text  
The flag does not have text after it, it is stored as True or False.  
The position does not matter.
```
@bot.argument("(delete-pinned)")
@bot.argument("count", str, 10)
async def clear(ctx, message):
```
`?clear --delete-pinned 100`
`?clear 100 --delete-pinned`

### [title] - Flag with text
The flag has text after it, either a single word, or words in quotes
```
@bot.argument("[title]")
@bot.argument("text+")
async def poll(ctx, message):
```
`?poll --title "My Poll" This is my poll.`

### dividend - A positional argument
Positional arguments without a flag. The order matters and they are required.
```
@bot.argument("dividend", int)
@bot.argument("divisor", int)
```
`?divide 10 2`

### name+ - A multiword argument

```
@bot.argument("[channel]", discord.TextChannel, "here")
@bot.argument("text+")
```
`?say --channel #bot This is the multiword argument`

### user* - An optional multiword argument
An optional multiword argument that must be the last argument.
```
@bot.argument("member*", discord.Member, "author")
```
`?avatar I'm calling myself nameless`
`?avatar`