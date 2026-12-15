## Week 1

### Day 1: Train and sample your first GPT

I'm training a very small model with shakespeare by characters! I always thought that GPT learns from word by word or we called it "token". Turns out, 256 of character is also can be called token, GPT can generate a character by character by learning how a word is created. That's the bizzare thing, becuase it can generate new words that doesn't have any meaning.

Here's the result of today:
step 0: train loss 4.2882, val loss 4.2812
step 2000: train loss 1.0722, val loss 1.4573

Training session ran for a total of approximately 1,268 seconds, which is about 21 minutes and 8 seconds on Google Colab's Tesla T4 GPU.

Samples:
```txt
KING RICHARD II:
Say they stir at the way to take and my children!
You that usurp his back that aneighbour of himself,
And make the moon in his tomb his life
And reeks not will incline violence;
Where he is not spelling in all the reckoning state
Of such tyranny and nor do this deserve:
I have that more not when I in the maid,
Nor Edward is constantly, for the king thrust for the
Till makes thy flesh that first doth of thy house!

GLOUCESTER:
Had you a hallow in courtesy?

KING EDWARD IV:
Say, 
---------------

Men pardon, I can do you think?

LEONTES:
I hope these words may be seen to be so.

PAULINA:
O, my lord!

LEONTES:
Madam, my good lord, when I have deserved you:
He is so too: sir, he's some still as you fear.

LEONTES:
Come; counsel: we are at one of the house.

LEONTES:
The nobility of the business, these lasts our subjects
Of such a beader, which in the Capitols, they of
Misery honours that the king's not which now to be allegiance.
```

My Take:
I noticed that the model can generate the NAME: with colon and separator using dashes, just like how shakespeare play would. it also able to repeat name like LEONTES. Although there's new word like "aneighbour" and most of the generated lines don't mean anything. I think we can train the model from movie scripts or classic books. We managed to make the loss from 4.x down to 1.x which indicates how the model are actually learning from the characters and texts (pretty sure lower means better).

Question for future learning:
1. How do the model know when to stop in a single line?
2. How do the model know to create new line after NAME:?
3. Does GPU matter on training time and memory only or quality too?
