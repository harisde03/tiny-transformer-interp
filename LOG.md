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

Reviewer's Notes (Claude):

Corrections to my take:
- "256 characters can be called a token": no. Here one character = one token, and there are 65 possible tokens (vocab size 65). 256 is the context length (`block_size`): how many past tokens the model reads before predicting the next one.
- "separator using dashes": the `---------------` lines are printed by `sample.py` between its 10 samples; the model didn't generate them. NAME: + colon + newline IS learned, though.
- "lower means better": correct. Loss = −ln(probability given to the right character), so 4.28 ≈ random guessing among 65 characters (ln 65 ≈ 4.17), and 1.46 ≈ about 23% probability on the right character.
- Missed: at step 2000 train loss (1.07) is well below val loss (1.46), a gap of 0.39 vs 0.18 at step 500. The model is starting to memorise the training text (overfitting).

Answers to my questions:
1. Stopping a line: a newline is just one of the 65 characters. Its probability rises after a typical line length or after punctuation; when `\n` is sampled, the line ends. The whole sample stops because `sample.py` caps it at 500 characters.
2. Newline after NAME:: in the training text "NAME:" is almost always followed by `\n`, so the model learned that pattern. *How* it does it inside (which attention head spots "capital letters, then a colon") is unknown for this model, and a good question for after Week 3.
3. GPU and quality: same settings + same steps = almost the same model, just faster or slower. A better GPU helps quality only indirectly, by letting you afford a bigger model or more steps.
