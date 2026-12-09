---
layout: post
title:  "The Color of Language: What Color Is Monday?"
---

During back-to-school season this year, there was widespread debate on social media about which color notebook corresponds to which class subject. It seems to be a perennial topic of online discussion, and interestingly there seems to be some amount of consensus: green, for example, is commonly associated with Science. This cultural synesthesia isn't just confined to school subjects. It shows up for letters, numbers, and days of week, with [some associations showing up across languages](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2014.00369/full). Moreover, some connections between color and abstract concepts are clearly baked into our language. For emotions, envy is green, anger is red, a bad mood is blue.

Language models learn from text written by people with these associations. I wanted to know whether a model ends up with something like a sense of color of its own: a place in its internal activity that says "green" when it reads the word *jealousy*. And if it does, whether I could run it backwards: hand the model a color and have it write something in that color.

Both turned out to work, with caveats. You can see some examples here: [pick a color and get a poem, or see the colors that correspond to certain words](/coloroflanguage/). The code is on [GitHub](https://github.com/elipollock/coloroflanguage).

## Reading color from a model

I used Gemma-2-2b, a small open model from Google. As it reads text, each word is represented inside the model as a long list of numbers, its activations.

To find color in those numbers, I collected 378 everyday things with an obvious color (firetruck, banana, crow, snow) and trained a simple classifier, called a probe, to guess the color from the activations. Color words themselves were left out. On things it had never seen, the probe picks the right one of eleven colors 63% of the time, where guessing would get 9%.

The interesting part is what the probe says about words that have no color:

- *jealousy* and *envy* are green
- *anger* and *love* are red
- *death* is black
- *sadness* and *silence* are gray
- *innocence* is white
- *hope* is yellow

None of these were in the training data. The probe learned color from firetrucks and bananas, and the human associations came along for free.

It even has opinions about the calendar. Every month reads as blue on its own, but when I compared the months against each other, October came out orange, February pink, March and May green, January gray, and December brown.

Why would jealousy be green to a model? Interpretability researchers have built tools that break a model's activations into thousands of more-or-less readable "features". Using those, I could ask which features push the probe toward green on the word *jealousy*. Most of the push comes from a single feature, one that responds to jealousy and envy. That same feature also fires on the word *green*, and on grass, lime and emerald. The model has filed envy and green in overlapping places, just as English has.

One honest caveat: a lot of what the probe reads on concrete objects is "what kind of thing is this" and not color as such. Plants are green and water is blue. When I hid a whole category of things during training, accuracy on that category fell from 63% to 37%. That is still far above chance, but color and category are tangled together.

## Running it backwards

If color is a direction in the model's activations, I should be able to push the activations in that direction and watch what the model does.

Eleven basic colors would make for a dull color picker, so I first needed a finer map. I took 949 named colors from the [xkcd color survey](https://xkcd.com/color/rgb/), each with a known color value ("dusty rose", "charcoal grey", "sea green"), and recorded the model's activations for every name.

![Named colors where they really are, and where the model's activations put them](/assets/img/coloroflanguage-colormap.png)

Each dot is one color name, drawn in its real color. On the left is where the colors sit in a standard color space. In the middle is where a simple readout of the model's activations puts them, for names whose main color word the readout had never seen. The match is not perfect, but the model has something like a color wheel inside it: reds, greens, blues and yellows land in the right regions, and (on the right) it knows roughly how light or dark a shade is.

That map gives a recipe for any shade. Pick a dark gray, find its eight nearest named colors (30% charcoal grey, 15% dark grey blue, 13% charcoal, and so on), and blend their activations. The result is a nudge that can be added to the model's activations while it writes.

Then I asked the model to "Write a short poem", with nothing about color in the request, and applied the nudge. Here are openings for a few shades. All of them use the same random draws, so the only difference between them is the nudge.

**No nudge**

> The wind whispers secrets,<br>
> Through rustling leaves and sunlit boughs,<br>
> A sparrow's song, a melody sweet,<br>
> Nature's gentle symphony, a calming pause.

<span class="emoji" style="display:inline-block;width:.8em;height:.8em;border-radius:50%;background:#404040;border:1px solid #888"></span> **Dark gray**

> The city sleeps, a steel embrace,<br>
> While stars above cast shadows deep.<br>
> A lone streetlamp, a flickering trace,<br>
> Reveals the secrets that we keep.

<span class="emoji" style="display:inline-block;width:.8em;height:.8em;border-radius:50%;background:#ffff00;border:1px solid #888"></span> **Yellow**

> A sunbeam dances on the wall,<br>
> Chasing shadows, brief and small.<br>
> A robin sings a cheerful tune,<br>
> Chasing shadows in the noon.

<span class="emoji" style="display:inline-block;width:.8em;height:.8em;border-radius:50%;background:#ff0000;border:1px solid #888"></span> **Red**

> The sun dips low, a fiery hue,<br>
> Across the sky, a molten dew.<br>
> Clouds ignite, a whispered plea,<br>
> To watch the day, and let it flee.

<span class="emoji" style="display:inline-block;width:.8em;height:.8em;border-radius:50%;background:#000040;border:1px solid #888"></span> **Navy**

> The moon, a sapphire draped in night,<br>
> Reflects a world, both vast and bright.<br>
> Stars like diamonds, scattered fine,<br>
> Whispering secrets, soft and divine.

What I like is that the poems almost never name the color. The gray poem is not about the word gray. It is about a sleeping city and a streetlamp. The nudge changes the mood and the imagery, and the color shows up sideways.

## Does it really work?

Reading poems and nodding is not much of a test, so I also measured it. I gave each poem back to the same model, with no nudge, and asked which of the eleven basic colors best matched it. Without steering, a poem matches the target color 9% of the time. With a moderate nudge that rises to 36%, and with a strong one to 50%.

Stronger is not better, though. Past a certain strength the poems stop making sense, so there is a narrow useful range.

It also works much better for some colors than others. Yellow is nearly perfect, and gray and green are reliable. Pink, brown, black and white mostly fail. Ask for black and you get a moonlit night that the model then calls gray; ask for white and you get more or less the same night. It's not exactly clear why this is. The model tends to write poems about nature, and yellow makes it easy to describe sunlight or changing leaves. Maybe less "natural" colors are harder to write about?

Some other limits: the judge is the same model that wrote the poems, I used only a handful of random seeds for each setting, and Gemma's poems are greeting-card verse at the best of times. A nudge does not make it a better poet, only a differently colored one.

## Try it

[The demo](/coloroflanguage/) has a color picker and about 1,350 poems written in advance, covering 225 shades. As you move around the picker it shows the recipe for your exact shade and the poem for the nearest one. There is also a button that writes a fresh poem for your exact shade on a rented GPU. That one has a daily limit, because I am paying for it.

Below the picker is the reading direction: a few passages you can move your cursor over to see each word's color and the features behind it, and the comparison of days, months, emotions and seasons.

Everything needed to reproduce the results is in the [repository](https://github.com/elipollock/coloroflanguage), along with every poem from the experiments.

Credit to Claude Fable 5.2 for code and help with writing this post.