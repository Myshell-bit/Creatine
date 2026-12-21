# Creatine and the brain

An interactive companion to a short talk on creatine beyond muscle. It's a single static page: guess first, then see what the studies say.

**Live page:** https://myshell-bit.github.io/Creatine/

## What it does

1. **Make your guess.** Five predict-then-reveal questions on memory, sleep loss and depression, each with a link to the study.
2. **Check your own situation.** Pick a situation to see a rough 1 to 4 evidence meter, the studies behind it, and safety flags.
3. **Read the studies yourself.** A link to the full study guide.

## Files

- `index.html`: the whole page (HTML, CSS and JavaScript in one file). No build step.

## Update it

- **Questions and answers:** edit the `Q` array in the script.
- **Situations, meter scores and study links:** edit the `S` (situations) and `L` (links) objects.
- **Safety flags:** edit the `F` array and the `renderAlert` function.
- **Wording:** edit the text in the HTML sections.

Commit to `main`. GitHub Pages redeploys in a minute or two.

## Host with GitHub Pages

Settings, Pages, Source: "Deploy from a branch", Branch: `main`, folder: `/ (root)`.

## Important

This is information, not medical advice. The research on creatine and the brain is early and the studies are small. Creatine should never replace an antidepressant or therapy that a clinician has prescribed. People with kidney problems or bipolar disorder, or who are pregnant, breastfeeding or under 18, should check with a doctor first.

The evidence meter is a rough reading of the studies, not a medical assessment. Check the numbers against the linked papers.
