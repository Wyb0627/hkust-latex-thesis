# PhD defense speaker notes

27 November 2026

Text headed “Q&A reference” is a navigation cue for the presenter.

## 001 · S01 · Structural Augmented Reasoning for Language Models

Good afternoon, everyone. I’m Yubo Wang, a PhD candidate advised by Professor Lei Chen. Today I’d like to talk about my thesis on structural augmentation for language models. The question behind this work is simple. When a model needs evidence to make a prediction or answer a question, how can we organize that evidence so the model can use it?

## 002 · BG01 · Background

Let me start with the difference between a task and the evidence for it. When people ask a language model when an event happened, the question tells the model what they want. But the date still has to come from somewhere. It may already be in the input, the model may know it, or the system may have to look it up. So the question and the information needed to answer it play different roles. We’ll see that with tables, text, and images.

## 003 · BG02 · Background

This table compares three kinds of sources a language model can use. We can have tables, text, and images. The middle column shows what is already available, and the last column shows what the model still needs to find or work out.

For a table, we can see the rows and columns, but we may still have to work out what the cells have in common. With text, the facts may all be there, just spread across different passages. And with an image, only a small part of the scene may matter for a given question. Sometimes the image gives us one clue and a passage gives us the rest. So what we need from each source depends on what we’re trying to answer.

## 004 · BG03 · Background: RAG

When the information we need is outside the input, one way to get it is retrieval-augmented generation, or RAG. It works in two steps. First, we look for evidence that fits the question. Then the model reads that evidence, reasons about it, and gives an answer.

For example, if we ask when Apollo 11 launched, the system can retrieve the launch record. The model can then use that record to answer that it launched in 1969. In my work, I use knowledge structure to help with the first step, so the model gets evidence that it can use together in the second.

## 005 · BG04 · Background: KG

A knowledge graph, or KG, is one way to organize evidence. It represents things like people and events as entities, and it names the relationships between them. We can then follow those relationships to connect facts.

For example, the person in this photo is Buzz Aldrin. Suppose we want to know which mission he flew on and in what year. In the graph, we can follow “flew on” from Aldrin to Apollo 11, and then “launched in” from Apollo 11 to 1969. So the full answer is that Aldrin flew on Apollo 11, which launched in 1969. Apollo 11 is what connects the two facts.

## 006 · BG05 · Background: KG

Now let’s give the model those same two facts in two different ways. On the left, they come back as separate records. The model has the facts it needs, but it still has to work out that both records refer to the same mission. On the right, the graph already connects those facts through Apollo 11. So the benefit here comes from organizing the evidence. We can give the model the link as well as the two facts it connects.

## 007 · S02 · Background

In the Apollo example, we wanted to connect facts about the same mission. Other tasks need other kinds of connections. For example, if I’m classifying a piece of text, I want to know which words point to a category. If I’m answering a question from several sources, I want to know which facts support the same answer. And if I have text and images, I may need to know which details refer to the same thing. So the structure we choose depends on what we want the model to do.

## 008 · S06 · Background

So the question I studied is how we can make good use of explicit knowledge structure to give a model the evidence it needs. Sometimes the structure we want is already there. A knowledge graph, for example, may already contain information about the people in a table. In other cases, we have the sources, but we need to organize them ourselves. We can build a structure once for a task, or we can build one for each question. Those three choices are how I’ll organize the four studies in this talk.

## 009 · S07 · Research timeline

During my study in HKUST, I research through three ways to give the model a useful knowledge structure. KGLink reuses an existing knowledge structure for tabular data augmentation. GORAG builds a knowledge structure for the classification task in order to narrow down the labels for new texts, compressing the LLM input contexts. AGRAG and MGRAG both build query-specific knowledge structures. AGRAG assembles a textual knowledge graph based on the facts a query needs. MGRAG does this for multimodal queries, where the relevant evidence can be in text or images, and it further designs an LLM Caching system for further RAG acceleration. These choices reflect what we want the model to produce.

## 010 · S08 · Research Overview

The table shows what each of the four studies starts with and what it needs to produce. In KGLink, the output is one type per column. In GORAG, it’s one of the classes available for a new text. In AGRAG, the model has to write an answer or summary from a text collection. And in MGRAG, the answer may need both an image and a passage. So even though all four studies use structure, what they ask the structure to give the model is different. I’ll start with the table case.

## 011 · S11 · KGLink

The first study is KGLink. The idea is to reuse a knowledge graph when the table leaves something out. To see what might be missing, let’s start with a name that could belong to two different people.

## 012 · S12 · KGLink · Motivation

Suppose the first name I see is Michael Jordan. Just from the name, I could be looking at the basketball player or the computer scientist Michael I. Jordan. But the next cell says Chicago Bulls. And when we go to the second row, we see Scottie Pippen with the same team. So the nearby cells give us a way to understand the names.

Now, the task here is to label the whole column. We want to know what its values describe. In this case, the first column describes people and the second describes teams. The team gives us a clue that helps with both identifying the person and understanding the column.

## 013 · S13 · KGLink · Motivation

Let me show why a language model on its own can struggle with this task. In this table, we can read the names, birth dates, and death dates. But the column label we want is Cricketer. The dates tell us when these people lived, but they give us very little evidence about the sport they played. So even if the model reads the whole table, some of the information it needs can still be missing.

There is also a problem with larger tables. The model can only read so much at once, so some rows or columns may be left out. That gives us a reason to bring in outside knowledge and to choose which parts of the table are most useful.

## 014 · S14 · KGLink · Motivation

So why not just look up the cells in a knowledge graph and use the types it gives us? In the figure, the graph calls these people basketball players or athletes. Both descriptions are right. But the dataset asks us to label the column Name. The graph can tell us what the values mean, while the expected label is at a different level of detail. That is what the paper calls the type granularity gap.

And sometimes the lookup gives us nothing useful, especially for numeric cells. So we want to use the graph for the clues it can bring in, while letting the language model learn which of the dataset’s labels fits the table.

## 015 · S15 · KGLink · Methodology

That is the idea behind KGLink. On the left, we match the cells to the graph, check the possible matches, and choose the rows that give us useful evidence. Then we collect descriptions of what the column might contain. That helps with the table that had too little context.

On the right, the language model reads the table with that evidence and predicts a label from the dataset. So if the graph gives a richer description than the label we need, the model can still learn how they relate. The yellow branch is part of that training. It helps the model learn what a column type means even when we hide the correct type from the input.

Q&A reference · Slide 151 (B72) · KGLink · Training Objectives

## 016 · S16 · KGLink · Methodology

The first step is entity linking. That means looking up what each cell could refer to. One name can match several people or other entries in a knowledge source. And if we pick a different match, the facts we bring back can be different too. So after we look up the candidates, we use the rest of the table to check which matches make sense.

## 017 · S17 · KGLink · Methodology

Here’s what that check looks like. Both people on the right could match the name Michael Jordan. But the player is linked to the Chicago Bulls, and the scientist has no such link in this example. Since Chicago Bulls is in the same row as the name, the player is the better match. KGLink looks for this kind of agreement between cells so that it can bring back facts about the right person.

## 018 · S18 · KGLink · Methodology

Once we have those matches, we still have to decide which rows to use. The first few rows in a file may not give us the best evidence. So we rank the rows by how well their cells link to the graph. We keep the rows with stronger links, and then use the entities in those rows to find possible descriptions of the column. This way we spend the model’s input on rows that tell us more about what the column contains.

## 019 · S19 · KGLink · Methodology

What does the model actually get for a column? First, it gets the table cells and descriptions of the possible types. Those descriptions go into the input as text. It also gets a second view of the graph evidence. We take a linked entity and its direct relationships and turn them into a set of numbers the model can use. The model brings those inputs together to choose the column label.

Q&A reference · Slide 151 (B72) · KGLink · Training Objectives

## 020 · S20 · KGLink · Methodology

During training, we show BERT two versions of the same table. One version includes the correct type, and the other hides it. The version with the type gives us a way to teach the model what that type means in this table. Then we ask the model to learn the same kind of representation from the version where the type is hidden.

At prediction time, we only have the table and the evidence we retrieved. So we want the model to recognize what the column describes from those clues. This gives us two things to check in the experiments. Does the extra evidence help, and does this training step help the model use it?

Q&A reference · Slide 151 (B72) · KGLink · Training Objectives

## 021 · S21 · KGLink · Experiments

We test that on SemTab and a modified version of VizNet. In both datasets, the model predicts one type per column. We use two measures. Accuracy is how often the model gets the label right. Weighted F1 also reflects how well it handles the different labels, with more weight given to the ones that appear more often. I’ll start with the accuracy comparison against RECA.

## 022 · S22 · KGLink · Experiments

The blue bars show KGLink. On SemTab, accuracy goes from 86.12 to 87.12 percent. On VizNet, the gain is bigger. It goes from 93.25 to 96.28 percent. So KGLink improves over RECA in both of these comparisons, and the clearest difference is on VizNet. The full table also shows how the methods compare on weighted F1.

## 023 · KGR · KGLink · Experiments

The left side of this table is SemTab and the right side is VizNet. Look at the last row for KGLink. It has the highest reported weighted F1 for both. If we look only at accuracy on SemTab, though, MTab is ahead at 89.10 percent. The table doesn’t give us a weighted F1 for MTab. So the ranking depends on which measure we look at.

## 024 · S23 · KGLink · Experiments

We also wanted to know what helped KGLink get these results. So we removed the training step for the hidden type in one version, and the extra graph evidence in another. In both cases, weighted F1 went down on both datasets. That tells us that the training step and the graph evidence each contributed in this test.

In KGLink, an existing graph could tell us something about the people in a table. In the next study, the information we need is about the labels of a particular task. So we have to build the structure from the task examples.

## 025 · S24 · GORAG

That second study is GORAG. To classify a piece of text, I want to know which of the available labels it could belong to. The labels come from the task, so we build a graph from its labeled examples. That graph can tell us which words point to which labels and give the model a shorter list to choose from. But there’s another part of the problem. In this setting, the list of labels keeps changing.

## 026 · S25 · GORAG · Motivation

We call this dynamic few-shot classification. Think of social media abuse detection. Over time, a new type of abuse may appear, and we may only have a few labeled examples for it. At the same time, the older labels are still possible. A message arriving in a later round could belong to a class from the first round.

So we need to add classes while keeping the earlier ones available. A common idea is to make more training examples from the few we have. But if those new examples repeat the same patterns, the model can still struggle with a different-looking message. That is why we looked for a way to give the model useful evidence from the examples we do have.

## 027 · S26 · GORAG · Motivation

Here you can see how quickly the set of choices grows on Web of Science. It starts with thirty-two labels, adds fifty-three in round two, and reaches one hundred and thirty-three in round four. A later text can still belong to any one of them.

One way to help the model is to retrieve examples and label descriptions and pass them in. But as that input gets longer, a few useful words can get lost in a lot of other text. So we use the structure to find which labels are worth showing for this particular text.

## 028 · S27 · GORAG · Methodology

This figure shows how GORAG responds to those problems. First, we build a graph from labeled examples. Some words give us better clues about a label than others, so we use weights to show that difference. Then for each new text, its own keywords guide which labels we look up. A single cutoff for every text would miss some of the clues we need.

The bottom half shows what happens after retrieval. The model reads the new text and the candidate labels, and it picks one. In this example it predicts Fraud. We can then use that prediction to add a new word to the graph, so the graph can learn from texts that arrive later as well as from the examples we started with.

Q&A reference · Slide 152 (B73) · GORAG · Edge Costs and Candidate Labels

## 029 · S28 · GORAG · Methodology

Our idea is inspired by how people classify text. For example, when we’re trying to decide which field a paper belongs to, a term like “neural network” can already give us a clue that it’s a computer science paper. So we often have a good idea of the field before we’ve read the whole paper.

GORAG uses the same intuition. In the example on this slide, a message labeled Fraud contains “Crypto,” “Billionaire,” and “In no time.” Because we know the label, we can connect each of those terms to Fraud. But the same word can be a clue for more than one class. So we keep the associations we’ve seen and let them help us with later texts.

## 030 · S29 · GORAG · Methodology

Just because a word appears in an example doesn’t mean it is a strong clue for that label. If every link counted the same, the search would have no way to tell stronger and weaker clues apart. So we give a link a lower cost when its keyword is a stronger signal in the examples with that label. The diagram marks one such link. Later, when we have more than one way to connect the words in a new text, these costs help decide which links to follow.

Q&A reference · Slide 152 (B73) · GORAG · Edge Costs and Candidate Labels

## 031 · S30 · GORAG · Methodology

Now suppose a new message arrives. Here we’ve picked out “Billionaire,” “In no time,” and “Elite.” The first two are already in the graph, so the search can start from them. But “Elite” is new. We don’t have a link for it yet. So we make this prediction with the words we already know, and we can come back to “Elite” once we have a label.

## 032 · S31 · GORAG · Methodology

We also want the retrieval to fit each text. A cutoff that works for one message can drop useful clues from another. So we start with the words from the new message that are already in the graph. In this example, Billionaire and In no time both connect through Fraud. More generally, GORAG looks for low-cost paths between the known keywords and takes the labels on those paths as candidates. So what comes back depends on the words in this message and how they connect.

Q&A reference · Slide 152 (B73) · GORAG · Edge Costs and Candidate Labels

## 033 · S32 · GORAG · Methodology

The paths we found contain both words and labels. For the prediction, we keep the labels and give the model their descriptions along with the original text. Here, Fraud is a candidate, and it’s also the label the model chooses. So the graph helps find the likely choices, and the model decides which one fits the full message.

Q&A reference · Slide 152 (B73) · GORAG · Edge Costs and Candidate Labels

## 034 · S33 · GORAG · Methodology

If the graph only uses the labeled examples we started with, it can miss words that show up later. Elite is one of those words here. We couldn’t use it to start the search, but now the model has predicted Fraud. So we record a link from Elite to Fraud, shown in green. The next time we see Elite, the graph has a clue it can use. We update the evidence available for later predictions without retraining the language model.

Q&A reference · Slide 152 (B73) · GORAG · Edge Costs and Candidate Labels

## 035 · S34 · GORAG · Experiments

To see whether that works as the label set grows, we test on three datasets. Web of Science classifies papers by research area. CAD looks for abuse in social media, and IFS-Rel classifies relationships described in text. In each setting, the model gets a few examples per class and more classes arrive over time. We measure how often it picks the right label in each round. I’ll start with Web of Science, using one example per class.

## 036 · S35 · GORAG · Experiments

Let’s follow the blue line for GORAG. It starts at about 0.49 and ends at about 0.44. So accuracy drops as the set of choices grows. But GORAG stays above the other methods shown in each round, even as the gap gets smaller for Entailment. This is one result on Web of Science. The full table also shows what happens when we give the model more examples and use different datasets.

## 037 · GOR · GORAG · Experiments

The chart we just saw comes from the middle block of this table. That’s Web of Science. Within each round, the columns show different numbers of examples per class, and the chart follows the one-example column across rounds. The blocks above and below are CAD and IFS-Rel. I’ll stay with Web of Science for the next comparison, where we change parts of the graph to see what they contribute.

## 038 · S36 · GORAG · Experiments

Here we compare two changes. In orange, we keep the graph fixed so it can’t learn from later predictions. In green, we keep the links but give them all the same cost. Both lines are below the full method in the four rounds shown. The drop is larger when we keep the graph fixed. So in this test, being able to add new associations matters as more labels are introduced.

## 039 · S37 · GORAG · Experiments

We can also ask how much text the model has to read after retrieval. In this IFS-Rel test, GORAG uses about 560 tokens per prompt, while NaiveRAG uses about 4,500 and GraphRAG uses about 9,300. So GORAG uses less than one eighth of NaiveRAG’s prompt length in this comparison. The reason is that the graph gives us a short list of labels and descriptions. But a summary is different. There is no fixed list to choose from, so we need to find the facts that the particular question asks for.

## 040 · S38 · AGRAG

That brings me to AGRAG. With GORAG, we built a structure for the classification task. Here, we start from a shared graph for an entire text collection, but we build a smaller structure for each question. That smaller graph connects the facts the answer needs. We also bring back the passages behind those facts, because the model needs enough detail to write an answer or a summary.

## 041 · S39 · AGRAG · Motivation

Suppose we ask which structures are at risk from the spread of kidney cancer and might also contribute to it. The facts we need can come from different passages. In the diagram, for example, Kidney cancer connects to Tumors through the relation labeled Spread.

This brings up a problem with earlier graph-based retrieval. Looking only near the starting entities can miss facts farther away. A graph search can also reach farther and still return just the passages. If it does that, the language model has to work out the connections itself. AGRAG gives it the connected facts as well as the passages, so it can see why those pieces of text belong together.

## 042 · S40 · AGRAG · Motivation

But how much of the graph should we give the model? If we stop after finding the shortest connections between the starting entities, the result can be too small for a question that needs several facts. In the highlighted area, we can see facts about blood vessels and lymph nodes. They are close to the first tree, but they aren’t part of it.

So AGRAG also looks at nearby facts. This matters for summarization because the opening connection may be correct and the answer can still leave out something important.

## 043 · S41 · AGRAG · Methodology

Here’s how that idea fits into the full method. We prepare the passages and the corpus graph once, on the left. Then when a question comes in, we use two ways to find evidence.

On the lower branch, we build a smaller graph for the question. The figure calls that step MCMI, short for Minimum Cost Maximum Influence. I’ll explain what that means in a moment. On the upper branch, we look for passages that match the question. The model gets both the connected facts and the passages, so it can use the connections and the details in the original text.

Q&A reference · Slide 153 (B74) · AGRAG · Graph Score and Expansion

## 044 · S42 · AGRAG · Methodology

There’s also a problem before we start retrieval. If we ask a model to name entities freely, it can sometimes add something that isn’t in the text. That can give the graph a bad starting point. So AGRAG uses statistics to select entity names from the text itself. Then it asks the language model to find relations between those entities.

We also keep a link back to the passage where each fact came from. That way, when we select a fact from the graph, we can find the text that supports it.

## 045 · S43 · AGRAG · Methodology

Once a question comes in, we need to decide where in that graph to start. So we look for facts that match what the question is asking. The entities in those facts are what I call the query anchors. They tell us where to begin looking for evidence. If we ask a different question about the same collection, we can start from different places in the very same graph.

## 046 · S44 · AGRAG · Methodology

The anchors give us somewhere to start, but we still need to decide which connections to follow. We look at two things. First, how well connected is an entity to the anchors? If it’s well connected, we give it more influence. Second, how closely does a fact match the question? If it’s more relevant, we give that link a lower cost. Together, those scores help us find links that are useful for this question and connect the entities that matter to it.

Q&A reference · Slide 153 (B74) · AGRAG · Graph Score and Expansion

## 047 · S45 · AGRAG · Methodology

Here is the first tree for the kidney cancer question. It connects the entities we started from, including Kidney cancer and Tumors. The score at the bottom captures what we’re looking for. A link is a better choice if its cost is low and the entities it connects have high influence. That’s the idea behind Minimum Cost Maximum Influence. So this first tree gives us a small set of facts that fit together and a place to start looking for what’s missing.

Q&A reference · Slide 153 (B74) · AGRAG · Graph Score and Expansion  |  Slide 106 (B27) · AGRAG Approximation Scope

## 048 · S46 · AGRAG · Methodology

Now we can ask whether any facts just outside that tree are worth adding. The orange boxes show two examples, blood vessels and lymph nodes. For each possible addition, we look at how much it costs to connect it and how much influence it has. So if a nearby fact gives us useful evidence at a low cost, it can join the graph. That is how the search can find information beyond the facts we needed for the first tree.

Q&A reference · Slide 153 (B74) · AGRAG · Graph Score and Expansion

## 049 · S47 · AGRAG · Methodology

The graph gives us the connections, but it can’t show all the detail in the original text. That’s why we also give the model passages. We take the source passages behind the selected facts and use a separate search to find other passages that match the question. The model reads those passages with the graph facts. So it can see which facts belong together and read the wording it needs to explain them.

## 050 · S48 · AGRAG · Experiments

To see whether this helps, I’ll focus on the Novel and Medical collections. We want to know a few different things about the answers. Are they correct? Do they include the information we asked for? And does the retrieved evidence support what they say? We call those measures accuracy, coverage, and faithfulness. For the summary results, I’ll start with coverage, because a summary can be correct about everything it says and still leave out something the question calls for.

## 051 · S49 · AGRAG · Experiments

The blue bars are AGRAG. Its coverage is 0.778 on Novel and 0.690 on Medical. If we compare that with GraphRAG, the difference is larger on Medical, where GraphRAG reaches 0.625. So in this comparison, AGRAG gets more of the required information into the answer. That is the result we want to look for when the question depends on several facts together. We can see how it fits into the full table next.

## 052 · AGR · AGRAG · Experiments

The summary results we just saw are in the middle-left of this table. The orange box marks the AGRAG row. The rest of the table covers other tasks, including creative generation, complex reasoning, fact retrieval, and classification. The measure changes with the task. For example, the fact retrieval block reports accuracy and ROUGE-L. These are results for the full system. So to see what the graph and the passages each contribute, we also test versions that leave one part out.

## 053 · S50 · AGRAG · Experiments

First, look at summary accuracy on Novel. With passage retrieval alone, it’s 0.522. When we add the initial tree, it goes up to 0.592. And when we let the graph expand, it goes up again to 0.643. So we can see a gain from connecting the first facts, and another gain from looking around them.

The Medical rows ask a different question. Here we look at coverage. If we remove the hybrid passage search, coverage falls from 0.690 to 0.420. So in that setting, the graph can connect useful facts, and the passages help fill out what the answer needs.

## 054 · S51 · AGRAG · Experiments

Of course, we also want to know how much time it takes. In this comparison, AGRAG saves thirty minutes when building the index for each collection, but takes eight minutes more to run the query set. If we put those two together, it saves twenty-two minutes for each collection in these runs. The distinction matters because we build the index once, while query processing happens each time someone asks a question.

## 055 · S52 · MGRAG

So far, we’ve been working with facts from text. My last study, MGRAG, also builds a structure for each question, but now we may need evidence from images as well as text. That changes how early we need the question. In AGRAG, we can extract the facts first and use the question to select them later. In MGRAG, the question can tell us what to extract in the first place. That matters when an image contains a detail we’d only notice if we knew what to look for.

## 056 · S53 · MGRAG · Motivation

Here’s an example. Suppose I want to know when a film with Irandhir Santos was released. His name gives me a clue, but it doesn’t tell me which film. The question also says that the poster shows martial arts. If we look at the poster, that clue points to The Assailant. Then we can use the text to find out that it was released in 2009. So we need the image to tell us which film to look up, and we need the text to give us the year.

## 057 · S54 · MGRAG · Motivation

This is one reason to wait for the question before deciding what to put in the graph. If we describe or index the whole image ahead of time, we may record who is in it or where the scene takes place. But we could leave out the martial arts kick shown here, and that is the detail this question needs.

So MGRAG gives the model the question and the original image together when it extracts facts. This gives it a reason to look for the kick. We build the part of the graph we need for this question, and the original image is still available when we write the answer.

## 058 · S55 · MGRAG · Motivation

Even if we find the right facts, we still need to know whether they answer the question. Suppose I ask whether A is C’s grandfather. The evidence says that A is B’s father and B is C’s father. If we look for one edge with the word Grandfather, we’ll miss it. But the two father links together give us the relationship we’re looking for.

So MGRAG matches the two people first and then asks what the whole path between them means. That lets it recognize the same relationship even when the evidence expresses it in more than one step.

## 059 · S56 · MGRAG · Methodology

Let me put those pieces together. On the left, we rank the text and image chunks so we know which to read first. In the middle, we read them with the question in mind, build a graph from the facts we find, and check whether paths in the graph support what the question asks.

There is also a cost after retrieval. The model has already processed some of this material to build the graph and may have to read it again to answer. On the right, we use the graph to decide which parts of that earlier work we can reuse. I’ll start with how we get the evidence and then come back to the cache.

Q&A reference · Slide 154 (B75) · MGRAG · Semantic Path Matching  |  Slide 155 (B76) · MGRAG · Graph-Aware KV Cache Score

## 060 · S57 · MGRAG · Methodology

The first decision is which pieces of evidence to read. We can compare the question with text directly. For an image, we use its caption to decide how promising it is and where to put it in the list. But once we’re ready to look for facts or write the answer, the model can see the original image. So the caption helps us decide where to look, while the image can still give us the detail we need.

## 061 · S58 · MGRAG · Methodology

We also need to tell the system what the evidence has to match. This graph shows the film question. We already know the actor is Irandhir Santos and that the poster should show martial arts. But we’re still looking for the film and its release year. That’s why Film and Year have question marks. A candidate film has to fit both the actor and the poster clue, and the year has to belong to that film.

## 062 · S59 · MGRAG · Methodology

With those requirements in mind, we take the next piece of text or the next image. We give it to the model with the question, so the model knows what to look for. Then we put the facts it finds into the evidence graph and keep a link to the source. After each update, we can see what the evidence now covers. In this way, the graph grows as we read more material, and we can still find where each fact came from.

## 063 · S60 · MGRAG · Methodology

To check the graph, we first ask which entities could match the ones in the question. Then we check how those entities are connected. For every relation in the question, we look for a path between the proposed matches that means the same thing. This matters because two entities can be the right ones without having the relationship we need. We accept a match when the evidence has a path for every relation the question asks for.

Q&A reference · Slide 154 (B75) · MGRAG · Semantic Path Matching

## 064 · S61 · MGRAG · Methodology

That match gives us a way to decide when to stop reading. If the current graph supports all the relations in the question, we can stop adding facts. If something is still missing, we read the next piece, as long as we haven’t reached the step limit. So when the useful evidence comes early in the ranking, we can stop earlier and avoid reading chunks that we don’t need for this question.

Q&A reference · Slide 154 (B75) · MGRAG · Semantic Path Matching

## 065 · S62 · MGRAG · Methodology

There is another way to save work. When the model reads a chunk during graph construction, it computes key and value states for its tokens. I’ll call these KV states. The same chunk may come back when we write the answer, this time alongside the question and the matched graph. So MGRAG keeps the work it can reuse and updates selected states to account for that new context. We don’t have to start from scratch each time we use the same chunk.

Q&A reference · Slide 155 (B76) · MGRAG · Graph-Aware KV Cache Score

## 066 · S63 · MGRAG · Methodology

How do we decide which cached states to update? A common way is to look at attention and score each token on its own. But one event in an image can be spread across several tokens. Looking at each token separately doesn’t tell us which ones belong to that event.

That’s where we use the graph. The first two terms look at attention to the question and to the graph. The third also looks at the fact the token belongs to and how that fact is connected. So when we choose which states to update, we can use both the token’s attention and its role in the evidence.

Q&A reference · Slide 155 (B76) · MGRAG · Graph-Aware KV Cache Score

## 067 · S64 · MGRAG · Experiments

To test MGRAG, we use MMQA and six subsets of MRAMG. In these datasets, a question can need information from both text and images. So they give us a way to test whether the model can use the two sources together. We report accuracy and other measures of how closely the answer matches a reference. I’ll start with the accuracy chart across the seven datasets.

## 068 · S65 · MGRAG · Experiments

On MMQA, the first pair of bars, accuracy goes from 0.7053 with VanillaRAG to 0.7442 with MGRAG. If we go across the chart, the MGRAG bar is higher for all seven datasets shown. But the size of the gap changes. The largest gain is on Web and the smallest is on Wiki. So the improvement shows up across the datasets, even though it varies from one dataset to another.

## 069 · MGR · MGRAG · Experiments

Those bars show accuracy. The original table, split into two panels here, also reports similarity, ROUGE-L, and BLEU. You can find the MMQA accuracy result on the left, with MGRAG in the last column. A dash means that the run went beyond three days. To understand the MMQA result a bit better, we also tested what happens when we change how the method finds its evidence.

## 070 · S66 · MGRAG · Experiments

The last row gives us the full MGRAG result of 0.7442 on MMQA. If we remove graph matching, accuracy goes down to 0.7260. If we use CLIP for the first ranking step, it’s 0.7376. And if we start with VanillaRAG retrieval but keep MGRAG’s matching and cache, it’s 0.6887. So in these tests, both the initial choice of evidence and the way we match the facts contribute to the result.

## 071 · S67 · MGRAG · Experiments

Now let’s look at caching. There are two ways to talk about time here. Time to first token is how long we wait before the model starts answering. Total time is how long the whole run takes. On MMQA, MGRAG starts in 3.2 seconds and completes the run in 4.3 hours, with an accuracy of 0.7442.

CacheBlend with VanillaRAG starts a little sooner, at 3.1 seconds, but takes 4.5 hours overall. So the method that starts first is different from the method that finishes first. In this table, MGRAG has both the shortest total time and the highest accuracy.

## 072 · S68 · MGRAG · Summary

Let me bring those two parts of MGRAG together. First, we build a graph that connects the facts we need across text and images. That helps us decide what evidence to give the model. Then, when we write the answer, the same graph helps us decide which parts of the earlier computation to update. So it helps the model both find the evidence and make use of work it’s already done.

## 073 · S69 · Discussion

Now let’s go back to the three choices from the start of the talk. In KGLink, we reused an existing graph to get descriptions that help with table columns. In GORAG, we built a structure for the task so the model could choose from a shorter list of labels. With AGRAG and MGRAG, what we need depends on the particular question. So both build a structure for that question, but they do it at different points in the process.

## 074 · S70 · Discussion

Here’s that difference. In AGRAG, we extract the facts when we prepare the collection. The question comes later and tells us which of those facts to select and connect. In MGRAG, we can use the question to decide what to extract from the text or image in the first place. So both end up with evidence for the current question. The difference is whether the question guides the selection of facts we already have, or also guides what facts we find.

## 075 · S71 · Discussion

The choices we make along the way also help explain where things can go wrong. If we link a name to the wrong person, we could start with the wrong facts. If we miss a connection, we could give the model only part of the evidence. And even when the right facts are there, the model still has to use them correctly. For example, a wrong prediction in GORAG can leave a bad association for the next query. In MGRAG, stopping early can leave useful evidence unread. These are places where we can improve how we build and update a structure.

## 076 · S72 · Future Directions

That brings me to two directions I’d like to explore. First, when should we update a structure, and what should trigger the change? An agent could use feedback from earlier queries to improve the evidence it keeps for later ones. Second, how should the structure adapt to different uses? Even in the same application, two people may ask very different questions or work in different areas. So I want to study how the structure can keep the connections that are useful for each of those uses.

## 077 · S73 · Conclusion

I started with a question about how to give a model the evidence it needs. Across these studies, I explored three choices. When useful knowledge is already available, we can reuse it. When the relationships belong to a task, we can build them from the task examples. And when the evidence depends on the question, we can build a structure for that question. The common idea is to organize the evidence around what the model has to do. In MGRAG, we also saw that the same structure can help decide what earlier computation to reuse.

## 078 · PUB01 · 1st Author Publications

These are my first-author publications. The four studies I presented today are KGLink, GORAG, AGRAG, and MGRAG. Together, they cover the three ways of using knowledge structure that I’ve discussed.

## 079 · S74 · Thank you!

Thank you for listening. I’m happy to take your questions.

## 080 · BI · Backup Index

This index links to backup slides for the four studies. Use it to find full results, method details, ablation studies and efficiency measurements.

## 081 · B01 · Experimental comparisons

KGLink tests column type prediction. GORAG tests label prediction as new classes arrive. AGRAG tests answers from text, and MGRAG tests answers from text and images as well as cache costs. The setup and metrics for each study follow from its task.

KGLink uses a 7:1:2 training, validation, and test split, runs on a Tesla V100, and averages three runs. GORAG evaluates 1, 5, and 10 examples per class. It uses Qwen2.5-7B for Web of Science and CAD, and GPT-4o for IFS-Rel.

## 082 · B02 · KGLink complete results (1/2)

Accuracy and weighted F1 are percentages. MTab has the highest SemTab accuracy, and the thesis does not report weighted F1 for MTab. The remaining rows show how KGLink compares with the other table annotation methods.

## 083 · B03 · KGLink complete results (2/2)

Accuracy and weighted F1 are percentages. MTab has the highest SemTab accuracy, and the thesis does not report weighted F1 for MTab. The remaining rows show how KGLink compares with the other table annotation methods.

## 084 · B04 · KGLink complete ablations

The full BERT row is the reference for the tests that remove one part of KGLink. The DeBERTa row keeps the method and changes the encoder. This lets us examine the effect of training, candidate knowledge, feature vectors, and encoder choice.

## 085 · B05 · KGLink Without KG Evidence

This subset has 315 tables and 612 columns across 26 labels. It includes 556 numeric columns and 56 nonnumeric columns. The table shows how well the model uses the cells when a column lacks linked graph evidence.

## 086 · B06 · KGLink row selection

With the row count fixed, KGLink's row filter scores higher than taking rows in their original order. The next plot changes how many rows the model reads.

## 087 · B07 · KGLink row budget

The plots show how the row count changes accuracy and time. The tested budgets include 10, 25, 50, and the available rows up to 64. The main setup uses 25 rows.

## 088 · B08 · KGLink runtime

KGLink takes 16.5 hours to train and 1.53 hours for inference in this test. RECA takes 80 and 9 hours. Doduo takes 1.96 and 0.07 hours. KGLink takes less time than RECA and more than Doduo.

## 089 · B10 · GORAG retrieval algorithm

Query keywords in the graph become terminals. We build an auxiliary graph where each edge stores the cost of a shortest path between terminals. A minimum spanning tree chooses which terminal pairs to connect. We trace those paths in the original, undirected graph and use its label nodes as candidates.

GORAG averages one minus normalized TF-IDF over the examples of the class that contain the keyword to obtain its edge cost.

Q&A reference · Slide 152 (B73) · GORAG · Edge Costs and Candidate Labels

## 090 · B11 · GORAG Inputs by Stage

New classes come with labeled support texts. Later query texts get labels from the model. GORAG links new query keywords to the predicted label, so a wrong label can affect later searches.

## 091 · B12 · WOS one-shot results (1/2)

Each class starts with one labeled example. The Web of Science test uses Qwen2.5-7B and reports exact label accuracy at each round as the label set grows.

## 092 · B13 · WOS one-shot results (2/2)

Each class starts with one labeled example. The Web of Science test uses Qwen2.5-7B and reports exact label accuracy at each round as the label set grows.

## 093 · B14 · WOS five-shot results (1/2)

Each class starts with five labeled examples. The Web of Science test uses Qwen2.5-7B and reports exact label accuracy at each round as the label set grows.

## 094 · B15 · WOS five-shot results (2/2)

Each class starts with five labeled examples. The Web of Science test uses Qwen2.5-7B and reports exact label accuracy at each round as the label set grows.

## 095 · B16 · WOS ten-shot results (1/2)

Each class starts with ten labeled examples. The Web of Science test uses Qwen2.5-7B and reports exact label accuracy at each round as the label set grows.

## 096 · B17 · WOS ten-shot results (2/2)

Each class starts with ten labeled examples. The Web of Science test uses Qwen2.5-7B and reports exact label accuracy at each round as the label set grows.

## 097 · B18 · Intent one-shot results (1/2)

Each intent class starts with one labeled example. The test uses GPT-4o and reports exact label accuracy at each round as the label set grows.

## 098 · B19 · Intent one-shot results (2/2)

Each intent class starts with one labeled example. The test uses GPT-4o and reports exact label accuracy at each round as the label set grows.

## 099 · B20 · Intent five-shot results (1/2)

Each intent class starts with five labeled examples. The test uses GPT-4o. In the final round, HippoRAG2 scores 0.5008 and GORAG scores 0.4988.

## 100 · B21 · Intent five-shot results (2/2)

Each intent class starts with five labeled examples. The test uses GPT-4o. In the final round, HippoRAG2 scores 0.5008 and GORAG scores 0.4988.

## 101 · B22 · Intent ten-shot results (1/2)

Each intent class starts with ten labeled examples. The test uses GPT-4o and reports exact label accuracy at each round as the label set grows.

## 102 · B23 · Intent ten-shot results (2/2)

Each intent class starts with ten labeled examples. The test uses GPT-4o and reports exact label accuracy at each round as the label set grows.

## 103 · B24 · GORAG round split analysis

Points one to four come from the four-round split. Points five and six come from the six-round split. Points seven and eight come from the eight-round split. The plots compare three ways to group the classes over time.

## 104 · B25 · CAD results by support size

CAD starts with four labels and adds three per round, reaching 13 labels. Round-one accuracy is 0.6125 in both settings shown. The final accuracy is 0.3133 with one example per class and 0.3146 with five examples per class.

## 105 · B26 · GORAG index growth

The intent graph index starts at 1,644 nodes, 1,771 edges, and 13.3 kilobytes at the first quarter of round one. The final index has 5,299 nodes, 5,503 edges, and takes 46.4 kilobytes. These sizes measure the graph index itself.

## 106 · B27 · AGRAG Approximation Scope

The graph score adds one term per edge: its cost divided by the sum of its endpoint influence scores. The 2-approximation applies to the first Steiner tree. The next stage uses the graph score to decide which neighbors to add.

AGRAG uses 256-token chunks with 32-token overlap. It maps five candidate triples before reranking and retrieves five hybrid passages using the average of dense and BM25 scores. Its main experiments use Qwen2.5-14B-Instruct on an A100 with 80 GB of memory. For expansion, it adds the best neighbor when the candidate connection cost divided by its influence is below the current subgraph score.

Q&A reference · Slide 153 (B74) · AGRAG · Graph Score and Expansion

## 107 · B28 · AGRAG answer metrics

Question answering uses a model to score correctness as zero, one half, or one. Classification checks for an exact label match. Coverage counts required items in the answer. Faithfulness checks claims against the retrieved context. ROG divides the length of the longest common subsequence by the length of the generated answer.

## 108 · B29 · AGRAG contextual summarization (1/2)

These results measure how much required information a summary includes and how well it follows the retrieved text. The main model is Qwen2.5-14B-Instruct. The table gives the results for Novel and Medical.

## 109 · B30 · AGRAG contextual summarization (2/2)

These results measure how much required information a summary includes and how well it follows the retrieved text. The main model is Qwen2.5-14B-Instruct. The table gives the results for Novel and Medical.

## 110 · B31 · AGRAG complex QA (1/2)

These question answering results use Qwen2.5-14B-Instruct. Each row gives the answer scores for Novel and Medical. The columns measure different parts of answer quality.

## 111 · B32 · AGRAG complex QA (2/2)

These question answering results use Qwen2.5-14B-Instruct. Each row gives the answer scores for Novel and Medical. The columns measure different parts of answer quality.

## 112 · B33 · AGRAG fact QA (1/2)

These question answering results use Qwen2.5-14B-Instruct. Each row gives the answer scores for Novel and Medical. The columns measure different parts of answer quality.

## 113 · B34 · AGRAG fact QA (2/2)

These question answering results use Qwen2.5-14B-Instruct. Each row gives the answer scores for Novel and Medical. The columns measure different parts of answer quality.

## 114 · B35 · AGRAG classification (1/2)

These classification tests use a fixed index with one training passage per label. The table reports exact label accuracy and recall on WOS and IFS-Rel with Qwen2.5-14B-Instruct. AGRAG has the highest displayed scores in this setup.

## 115 · B36 · AGRAG classification (2/2)

These classification tests use a fixed index with one training passage per label. The table reports exact label accuracy and recall on WOS and IFS-Rel with Qwen2.5-14B-Instruct. AGRAG has the highest displayed scores in this setup.

## 116 · B37 · AGRAG creative generation, Novel (1/2)

The creative writing task reports three scores. Accuracy measures correctness. Coverage measures how much required information appears in the answer. Faithfulness checks whether the retrieved evidence supports the answer's claims. A change can raise one score and lower another.

## 117 · B38 · AGRAG creative generation, Novel (2/2)

The creative writing task reports three scores. Accuracy measures correctness. Coverage measures how much required information appears in the answer. Faithfulness checks whether the retrieved evidence supports the answer's claims. A change can raise one score and lower another.

## 118 · B39 · AGRAG creative generation, Medical (1/2)

The creative writing task reports three scores. Accuracy measures correctness. Coverage measures how much required information appears in the answer. Faithfulness checks whether the retrieved evidence supports the answer's claims. A change can raise one score and lower another.

## 119 · B40 · AGRAG creative generation, Medical (2/2)

The creative writing task reports three scores. Accuracy measures correctness. Coverage measures how much required information appears in the answer. Faithfulness checks whether the retrieved evidence supports the answer's claims. A change can raise one score and lower another.

## 120 · B41 · AGRAG Retrieval Ablation

On Novel creative generation, removing hybrid retrieval raises faithfulness from 0.513 to 0.519 and lowers coverage from 0.386 to 0.343. Adding passages helps the model include more required information in this test.

## 121 · B42 · AGRAG parameter sensitivity

These plots show how retrieval settings affect the scores on Novel and Medical. During expansion, the current graph ratio is the cutoff. A new neighbor must have a lower cost-to-influence ratio to join the graph.

## 122 · B43 · AGRAG on Smaller Hardware

This configuration uses Qwen3-4B-Instruct-2507 on two RTX 2080 Ti GPUs. On Novel, AGRAG-L takes 44.7 minutes to index and 132.1 to query. HippoRAG2-L takes 55.7 and 131.2. On Medical, AGRAG-L takes 14.4 and 167.3 minutes.

## 123 · B44 · MGRAG matching details

The method picks an anchor using entity similarity. A modified VF2 search then proposes entity matches. For each query relation, the method grows a path up to a fixed length and checks its meaning. Every query relation needs a path that passes. The method joins the accepted paths to form the match.

Q&A reference · Slide 154 (B75) · MGRAG · Semantic Path Matching

## 124 · B45 · MGRAG complete answer results (1/5)

The main evaluation reports results on seven datasets using Qwen2.5-VL-7B-Instruct. A dash marks a run that exceeded three days. The columns report semantic similarity, answer accuracy, ROG, and BLEU.

## 125 · B46 · MGRAG complete answer results (2/5)

The main evaluation reports results on seven datasets using Qwen2.5-VL-7B-Instruct. A dash marks a run that exceeded three days. The columns report semantic similarity, answer accuracy, ROG, and BLEU.

## 126 · B47 · MGRAG complete answer results (3/5)

The main evaluation reports results on seven datasets using Qwen2.5-VL-7B-Instruct. A dash marks a run that exceeded three days. The columns report semantic similarity, answer accuracy, ROG, and BLEU.

## 127 · B48 · MGRAG complete answer results (4/5)

The main evaluation reports results on seven datasets using Qwen2.5-VL-7B-Instruct. A dash marks a run that exceeded three days. The columns report semantic similarity, answer accuracy, ROG, and BLEU.

## 128 · B49 · MGRAG complete answer results (5/5)

The main evaluation reports results on seven datasets using Qwen2.5-VL-7B-Instruct. A dash marks a run that exceeded three days. The columns report semantic similarity, answer accuracy, ROG, and BLEU.

## 129 · B50 · MGRAG substitutions, MMQA (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 130 · B51 · MGRAG substitutions, MMQA (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 131 · B52 · MGRAG substitutions, Arxiv (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 132 · B53 · MGRAG substitutions, Arxiv (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 133 · B54 · MGRAG substitutions, Manual (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 134 · B55 · MGRAG substitutions, Manual (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 135 · B56 · MGRAG substitutions, Web (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 136 · B57 · MGRAG substitutions, Web (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 137 · B58 · MGRAG substitutions, Wiki (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 138 · B59 · MGRAG substitutions, Wiki (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 139 · B60 · MGRAG substitutions, Wit (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 140 · B61 · MGRAG substitutions, Wit (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 141 · B62 · MGRAG substitutions, Recipe (1/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 142 · B63 · MGRAG substitutions, Recipe (2/2)

OpenIE and STAT replace the graph construction step. The other rows change the matching step to test different ways to compare the query with the evidence.

## 143 · B64 · MGRAG by query hop count (1/2)

The six-hop group has 220 queries, and the three-hop group has 2,357. MGRAG improves the reported answer scores in each group and takes longer than VanillaRAG. The groups contain different questions.

## 144 · B65 · MGRAG by query hop count (2/2)

The six-hop group has 220 queries, and the three-hop group has 2,357. MGRAG improves the reported answer scores in each group and takes longer than VanillaRAG. The groups contain different questions.

## 145 · B66 · MGRAG module costs (1/2)

Graph construction is the largest listed time component. On MMQA, it takes 193 minutes, matching takes 0.14 minutes, and answering takes 8.9 minutes. The reported total is 248.1 minutes. The table lists this total separately from the module times.

## 146 · B67 · MGRAG module costs (2/2)

Graph construction is the largest listed time component. On MMQA, it takes 193 minutes, matching takes 0.14 minutes, and answering takes 8.9 minutes. The reported total is 248.1 minutes. The table lists this total separately from the module times.

## 147 · B68 · MGRAG inverse ablations (1/2)

Adding matching to HippoRAG2 raises accuracy and reduces total time in this table. Adding graph-based recomputation raises accuracy further and adds some time. The changes to VanillaRAG raise accuracy and take more time.

## 148 · B69 · MGRAG inverse ablations (2/2)

Adding matching to HippoRAG2 raises accuracy and reduces total time in this table. Adding graph-based recomputation raises accuracy further and adds some time. The changes to VanillaRAG raise accuracy and take more time.

## 149 · B70 · MGRAG matching parameters

The plots vary the similarity threshold and the path length limit. The thesis reports that 0.6 and a three-edge limit worked well in these tests. A higher threshold requires a closer match. A longer limit lets the method test paths with more links.

MGRAG uses 256-token chunks with 32-token overlap, retrieval amount five, and bge-base-en-v1.5 for coarse ranking. The main experiments use Qwen2.5-VL-7B-Instruct on an A100 with 40 GB of memory. The MMQA ablation that uses VanillaRAG retrieval with MGRAG matching and caching retrieves five chunks.

Q&A reference · Slide 154 (B75) · MGRAG · Semantic Path Matching

## 150 · B71 · MGRAG Failure Cases

A caption can leave out a useful detail, and the query or evidence step can miss a fact. The path search can miss a valid match, or a wrong match can stop the search too soon. Better source links and targeted tests could help find and fix these errors.

## 151 · B72 · KGLink · Training Objectives

DMLM is Distilled Masked Language Model. The weighted sum in its displayed loss uses the masked distribution as the weight and the true-type distribution inside the logarithm, following the original printed expression. The column classifier uses cross-entropy over dataset labels.

The original paper’s joint-loss equation swaps the sigma subscripts relative to its framework figure. This card follows the thesis and the figure, with sigma zero for classification and sigma one for the auxiliary loss. The two task scales are trained separately.

## 152 · B73 · GORAG · Edge Costs and Candidate Labels

Stronger term associations yield lower edge costs. The average uses the texts already associated with that keyword and label pair. Support texts use their given labels. Newly added query keywords are associated with the predicted label.

The search connects known query keywords. Only nodes that are also available class labels are passed on as candidate labels.

## 153 · B74 · AGRAG · Graph Score and Expansion

The first equation adds a cost-to-influence term for every included edge. It uses both endpoint scores. The expansion ratio uses the influence of the new node alone.

The algorithm tries the candidate with the smallest ratio. It adds that node and its connecting edge if the inequality is strict. It then updates the subgraph and tests the new neighborhood. The approximation statement applies to the initial tree stage.

## 154 · B75 · MGRAG · Semantic Path Matching

The query relation may match a multi-edge evidence path. The path vector aggregates the vectors of the relations on that path. For each proposed mapping, score the best path for every query edge and sum these scores. The two mapped entities must separately pass the cosine threshold, and each query edge must have a path above the same threshold.

The formula states the optimization objective. The method uses a bounded search to generate and test candidate paths.

## 155 · B76 · MGRAG · Graph-Aware KV Cache Score

The score adds attention to the question, attention to the serialized matched graph, and a feature from the token’s associated fact. Each of the fact’s endpoint scores averages four centrality measures: degree, betweenness, eigenvector, and closeness.

At each model layer, the highest-ranked fraction of tokens is recomputed. The other key and value states are reused.

