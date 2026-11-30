---
title: LLM as a next-token predictor
tags: [concept, llm, course]
updated: 2026-11-29
sources:
  - raw/2026-11-29-heptabase-knowledge-graph.md
---

# LLM as a next-token predictor

Tom started the Become an AI Researcher course on 2026-11-23. Lesson 1, What an LLM Predicts, is ended. Lesson 2, How Networks Learn, has one note and is not finished. The learning order lives on the AI Researcher board. It says to use only materials already on Learn AI Material, and not to add books that are not there.

This is Tom's course, not the survey on [[reasoning-language-models]] or [[agentic-reasoning]]. Those pages can stay. They are not a substitute for these notes.

## What the model is scoring

An LLM is a function from a token prefix to a probability over a fixed vocabulary:

$$
P(\text{next token} \mid \text{preceding tokens})
$$

The forward pass maps token ids to a logit vector, then softmax makes those logits sum to 1. The model does not pick one stored fact. It scores every token. The host then samples one, appends it, and runs the pass again. That loop stops when an end-of-text token wins, not when the model "decides it is done thinking."

Chat templates are scaffolding for that loop. They turn a conversation into a script so the likely continuation is an assistant reply. They do not add a second model.

## Why two calls can disagree

The function itself is deterministic. Sampling is the random wrapper. Greedy decoding takes the max logit and often loops or sounds dull. Temperature divides the logits before softmax: low temperature sharpens the distribution, high temperature flattens it. Top-k and top-p cut the tail before the draw.

`temperature=0` is still not a proof of identical outputs. Floating-point addition is not associative, GPU reductions run in parallel, and ties need a rule. A seed does not erase that. The notes treat this as a systems fact, not as the model changing its mind.

## Pretraining is cross-entropy on the next token

There is no labeled answer key. The next token in the text is the label. The loss is cross-entropy, not `1 - P`, because the log punishes a confident wrong token harder than a mild miss. Backpropagation then moves every weight by how much it changed that loss.

The notes' scale claim is qualitative: the data is lifetimes of text, the compute is counted in FLOPs, and the useful behavior is a side effect of that one objective. They do not give a parameter count Tom should memorize. Do not invent one.

## Fluency is not truth

High probability means the token was common after that prefix. Fiction, slogans, and myths are common too. A fluent wrong sentence can also feed the next step, so one bad token raises the chance of the next one. Post-training can steer the continuation toward an assistant style. The notes say that is steering, not a rewrite of the pretrained weights into a fact database.

The check question in the learning order is explicit: "it hallucinates" fails. The required answer connects the false sentence to what pretraining optimized.

## Lesson 2 has only the first layer

Neurons, Layers, Weights is in progress. The note uses MNIST as the picture: 784 inputs, hidden layers, 10 outputs, and a weight on each connection. A layer as matrix math, the loss number, and gradient descent are still unstarted. Do not compile those from the lesson plan titles.

The learning order's later steps, tokens and Transformers in Hands-On Large Language Models chapters 1 to 3, are also not notes yet. The PDF and the 3Blue1Brown videos were touched. Their bodies were not read for this sync.

## What this does not replace

- [[reasoning-language-models]] is the blueprint for search, supervision, and test-time compute. The KV-cache note there agrees with this course: caching past keys and values is why streaming does not recompute the prefix. No contradiction.
- [[agentic-reasoning]] describes tool loops and post-training as a research map. The course roadmap names those as later topics. They are not studied here yet.
- [[distributed-systems-course]] mentioned two-line stubs with similar titles. Those stubs are not these notes.

## References

- [[2026-11-29-heptabase-knowledge-graph]] — AI Research Learning Order, the AI course roadmap, Next-Token Probability Function, Why Answers Differ, Pretraining at Scale, Fluent but False, the Lesson 1 note, and Neurons, Layers, Weights. PDFs and videos were not read.
