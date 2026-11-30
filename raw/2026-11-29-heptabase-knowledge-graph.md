---
title: Heptabase knowledge graph snapshot and active learning notes
source_url: heptabase://local-knowledge-graph
captured_at: 2026-11-29
scope: Full card and whiteboard topology plus note text that is new or materially changed since the 2026-11-18 snapshot. Notes already captured there are listed, not copied.
prior_snapshot: raw/2026-11-18-heptabase-knowledge-graph.md
---

# Graph topology

Captured 2026-11-29 from the local Heptabase CLI (0.13.0). Read-only. Compared with [[2026-11-18-heptabase-knowledge-graph]]. Note text already in that snapshot is not copied again.

## Counts

- Cards in the library: 857 (note 406, journal 296, pdf 64, video 51, highlight 40). Prior snapshot: 752 and did not count highlights. The 2026-11-22 log counted 772, including 20 highlights, 348 notes, and 289 journals.
- Whiteboards: 18. Prior snapshot: 16. Two boards are new.
- Tags: one tag, `orphan` (`f7997b95-ff69-45df-b97f-45770bdcff28`), now with 0 cards. The 2026-11-18 snapshot said 7. The 2026-11-22 log already recorded the drop to 0. Still organization, not a new claim.
- Objects edited on or after 2026-11-18: 119 (65 notes, 8 journals, 40 highlights, 2 existing PDFs, 4 existing videos). Journals were not read. PDF and video bodies were not read.

## Whiteboard hierarchy

Parent boards with no cards of their own are still folders. Counts are live card instances, including trashed instances that the board still lists.

- Courses (0 cards, last edited 2026-11-05)
  - Database and Distributed System (4 notes, last edited 2026-11-05). Same count as 2026-11-18.
    - Course Material (67 cards, last edited 2026-08-29). Same count. The Google File System PDF was touched 2026-11-23. Body not read.
  - AI Researcher (`f53677db-357e-4ea0-93de-a9cd29c54b37`, created 2026-11-23, 2 notes). The prior snapshot named an AI Researcher board last edited 2026-10-31 and did not store its id. This live board's created time is 2026-11-23. Learn AI Material is its child. Treat the new created time as a board reset or a CLI timestamp change, not as proof that the old card pile was deleted.
    - Learn AI Material (47 cards). Same count as 2026-11-18 (39 PDFs and 8 videos). Four videos and the Hands-On Large Language Models PDF were touched. Bodies not read.
- DevOp (0 cards, last edited 2026-11-04)
  - DevOp Intro (67 notes)
  - DevOp All (201 notes)
  - AWS Infrastructure with Terraform (38 notes, last edited 2026-10-29)
  - Helm and Helmfile (26 notes)
  - Computer Network Foundation (71 notes)
- Backend Engineer (22 notes, last edited 2026-09-26)
  - go-backend (40 cards, last edited 2026-11-03). Same count as the prior snapshot's 38 notes plus 2 PDFs. No card edited on or after 2026-11-18.
- Work (2 notes, last edited 2026-09-26)
- Browser Histroy (20 notes, last edited 2025-11-13)
- Life (31 notes, last edited 2025-06-25). Same count as 2026-11-18. No card edited on or after 2026-11-18.
- Brief Intro About China & Taiwan (`15cffa89-edc5-4195-959d-0df76e47a7fa`, created 2026-11-25, 48 notes). New.
- AI 開發工作流程研究 (pstack vs Grill Me) (`1a8940e1-87ef-430b-89e7-313f80812c24`, created 2026-11-24, 5 note instances). New board. All five instances are `availability: trashed`. `object read` returned card not found. Text was not captured. Do not treat the titles as studied claims.

## What changed since 2026-11-18

### New durable learning

1. **GFS lesson, continued.** Distributed Systems Mastery Lesson 4, GFS Foundations, is open. Design Goals and Assumptions (`5e4c9a75-b099-443e-8530-71e61da7e76b`) is covered. Master and Chunkservers (`b8ed1386-d11a-42a7-9271-34fbc1bdefc4`, created 2026-11-23) is in progress. Master state, the read path, and the review part are not started. No lesson note card yet.
2. **AI researcher course, started.** Goal "Develop Deep AI Research Judgment" and course Become an AI Researcher were created 2026-11-23. Lesson 1, What an LLM Predicts, is ended. Lesson 2, How Networks Learn, is open on Neurons, Layers, Weights only.
3. **China and Taiwan timeline.** A new board, written in Traditional Chinese, with ten periods, three rows, a reading guide, and short Q&A cards. The guide says the cards are from existing knowledge and were not checked against sources one by one.

### Deeper understanding, not a new claim

- Design Goals and Assumptions was edited 2026-11-23. The body diff against the 2026-11-18 snapshot is yellow markup plus one Chinese gloss on the heading "The 2003 Crisis." The GFS claims are unchanged. Text is not copied again.

### Contradiction with the 2026-11-18 change list

The 2026-11-18 change list called Design Goals and Assumptions a DDIA chapter 1 note, together with Reliability and Faults, Describing Load, and Performance and Scaling. The text stored under Note 2 in that snapshot is the GFS lesson, and this run confirms the same card is the GFS Lesson 4 artifact. The other named notes were not edited on or after 2026-11-18, so they were not re-read. Do not use the change-list label. Use the stored Note 2 text. The older snapshot was not edited.

### Reorganization, not a new claim

- The `orphan` tag still has 0 cards.
- AI Researcher board created time is 2026-11-23. See the hierarchy note above.
- Five pstack / Grill Me notes were placed on a new board and then trashed. Titles only. Bodies unavailable.

### Not copied, because this snapshot does not treat them as study notes

- Eight journals dated 2026-11-28, 2026-11-29, 2026-11-30, and 2026-12-06, plus older journals touched in the same window. Not read.
- Forty highlight cards, mostly 晶片戰爭, 致富心態, and 我用死薪水輕鬆理財. Titles only. Not a replacement for the timeline notes.
- Two touched PDFs and four touched videos. Existing cards. Bodies not read.
- Empty note `a7dfe2ec-5d8d-4886-b193-a412c35e6785`, created 2026-11-24. One blank heading. Not copied.

### Not read, and not a studied conclusion

- Data Systems Deep Dive Lesson 2, Maintainability and DBMS Design, has a plan and no artifact cards. Same status as the 2026-11-22 log.
- Local-first elective: no new note. Still designed, not studied.
- Terraform, VPC, Helm, go-backend, and Life did not move.

## Note text captured this run

Full text below is only for notes that are new, or whose body was not already in the prior snapshot. Line-number prefixes are the CLI's.

## Note 1: AI Research Learning Order

- id: `0a9c1bb7-c814-4f73-8307-d5535350fe33`
- created: 2026-10-04T06:37:57.855Z
- last_edited: 2026-11-23T13:46:31.449Z
- whiteboards: AI Researcher
- change: new since 2026-11-18; full text was not in the prior snapshot

card "AI Research Learning Order" [0a9c1bb7-c814-4f73-8307-d5535350fe33] 541 lines
--- Databases ---
none
1	# AI Research Learning Order
2	
3	This is the reference learning order for the Become an AI Researcher course. Use only materials already on the Learn AI Material whiteboard. Do not add books, papers, or derivations that are not there.
4	
5	Page numbers are printed book pages, not PDF viewer pages. For Hands-On Large Language Models, printed page is approximately PDF page minus 7.
6	
7	## How to use this
8	
9	- Open only the material named in the current step. Do not read a reference book from the beginning.
10	
11	- Branches A, B, and C are not the main line. Enter them only when their condition says so.
12	
13	## Main line
14	
15	### 0. What an LLM is predicting
16	
17	Material: <hepta-mention type="videoCard" id="0f77293f-0325-4d5d-8727-b82ba666145e">Large Language Models explained briefly</hepta-mention>
18	
19	Contradiction: A model can sound fluent without knowing the fact it states.
20	
21	Read: Watch the whole video. This is intuition, not evidence.
22	
23	Watch for: What pretraining optimizes, what the next token is, and why fluency still produces false statements.
24	
25	Check: Why can the model state a false thing confidently? Answer from what it was trained to optimize. Do not stop at "it hallucinates."
26	
27	Fail if: The learner says only "LLMs hallucinate," or says only "it predicts the next word," without connecting those two claims.
28	
29	Hints: First ask how a student scores on an exam that rewards only smooth word transitions. Then point back to the video's pretraining and next-token explanation. Only then say that high probability is not the same as truth.
30	
31	Key takeaway: This video has no experiment: the comparison is "none," and the failure is "fluency mistaken for truth."
32	
33	### 1. How error changes weights
34	
35	Material: <hepta-mention type="videoCard" id="cdfb737a-5086-4f9f-8427-1d609493f63b">But what is a neural network? | Deep learning chapter 1</hepta-mention>, <hepta-mention type="videoCard" id="2b2b4652-09be-4142-8d1f-42fab9993667">Gradient descent, how neural networks learn | Deep Learning Chapter 2</hepta-mention>, <hepta-mention type="videoCard" id="ee889f1e-793d-4884-b532-92f85cca568f">Backpropagation, intuitively | Deep Learning Chapter 3</hepta-mention>. Add <hepta-mention type="videoCard" id="97cdf036-1c83-4191-bebc-c4def5f221c7">Backpropagation calculus | Deep Learning Chapter 4</hepta-mention> only if the calculus blocks you.
36	
37	Contradiction: You can see the last layer answer wrong, but that error still has to reach the earlier weights.
38	
39	Read: Watch the first three videos in order. The fourth is optional.
40	
41	Watch for: Layers, weights, loss, gradient, and backpropagation.
42	
43	Check: If you change only the output layer, why do the hidden-layer weights still not know which way to move?
44	
45	Fail if: The learner recites "backprop is the chain rule" or "follow the gradient" without saying how the error passes through an intermediate layer.
46	
47	Hints: First use an assembly line where the final inspection fails and each station needs its own contribution. Then point to the formula-free walkthrough in the third video. Only then define the gradient as the loss's sensitivity to each weight.
48	
49	Key takeaway: The comparison is "forward pass only, no loss."
50	
51	### 2. Where tokens, embeddings, and Transformers fit
52	
53	Material: <hepta-mention type="pdfCard" id="d0629059-7655-4d61-a341-bb92d68bd0cf">Hands-On-Large-Language-Models</hepta-mention>
54	
55	Contradiction: Text is not numbers, but the model can only compute on numbers. Something in the middle was replaced.
56	
57	Read: Chapters 1 to 3, printed pages 1–157. Build the picture in Chapter 3 before stopping on formulas.
58	
59	Watch for: What a token cuts, what an embedding preserves, and what attention is being asked to solve in Chapter 3.
60	
61	Check: After replacing the word "bank" with one vector, what information is still missing so that attention is needed rather than that vector alone?
62	
63	Fail if: The learner says only "an embedding is a semantic vector" or "attention looks at important words," without explaining why one fixed vector cannot represent context.
64	
65	Hints: First ask how one vector can represent the same word pointing to different things in two sentences. Then point to embeddings in Chapter 2 and self-attention in Chapter 3. Only then separate the word vector from the context mixture.
66	
67	Key takeaway: This is a textbook. For the failure, name the diagram that most easily creates false understanding.
68	
69	### 3. Only the math that blocks the papers
70	
71	Material: <hepta-mention type="pdfCard" id="35923e2a-9d53-464d-8ef8-203d9438ad7f">Ed 5, Gilbert Strang - Introduction to Linear Algebra (2016, Wellesley-Cambridge Press)</hepta-mention>, <hepta-mention type="pdfCard" id="0471d689-b157-4e17-afdd-e93a876c7b8b">a_first_course_in_probability</hepta-mention>, <hepta-mention type="pdfCard" id="a114a9a4-b6dd-4b63-8edb-56321c6b406f">goodfellow2016deep_learning</hepta-mention>. Open <hepta-mention type="pdfCard" id="a5eb77a7-b074-4470-8d67-1e8995787f3d">Calculus Early Transcendentals 9th Edition Metric Edition by James Stewart, Daniel Clegg, Saleem Watson</hepta-mention> only when calculus blocks you.
72	
73	Contradiction: Every symbol in a paper looks familiar, but the combination does not say what it does to data.
74	
75	Read: Strang, Chapters 1–4 and 6–7. Ross, only conditional probability, expectation, and variance. Goodfellow, Chapters 2–5 and 11. Do not read any of the four from the beginning.
76	
77	Watch for: Vectors, matrix multiplication, SVD, probability, gradients, and overfitting. Open a book only for the next equation you cannot read.
78	
79	Check: In one neural-network layer, what does multiplying a matrix by a vector do? What random thing is an expectation averaging over?
80	
81	Fail if: The learner gives only a formula, or says only "linear transformation" or "average," without mapping it to weights, data, or loss.
82	
83	Hints: First say that each output is a weighted mixture of the inputs. Then point to matrix-vector multiplication in Strang and Chapters 2–4 in Goodfellow. Only then define the gradient as the loss's sensitivity to a weight.
84	
85	Key takeaway: The comparison is "symbols memorized but not mapped back to a model."
86	
87	### 4. The data flow inside attention
88	
89	Material: <hepta-mention type="videoCard" id="b6818c18-d68f-4719-9e01-bbb4e6be4b4f">Transformers, the tech behind LLMs | Deep Learning Chapter 5</hepta-mention>, <hepta-mention type="videoCard" id="b05123d2-b706-40aa-bab5-7f2516147b05">Attention in transformers, step-by-step | Deep Learning Chapter 6</hepta-mention>
90	
91	Contradiction: Step 2 gives the picture, but not where Q, K, and V come from or where the mixture is written back.
92	
93	Read: Watch both videos in order. Then go straight to Step 5. Do not add derivations the papers do not contain.
94	
95	Watch for: Q, K, V, softmax, and why training-time computation can be parallel.
96	
97	Check: A sentence has 100 tokens. Which tokens does self-attention read to form the new representation of token 37? Why does that computation not have to wait for token 36 to finish?
98	
99	Fail if: The learner says only "Q, K, and V are three vectors" or "softmax makes weights sum to one," without saying that token 37's new representation is a weighted mixture of all tokens.
100	
101	Hints: First ask whether person 37 must wait for person 36 to finish their notes before consulting the whole room. Then point to the step-by-step matrices in the second video. Only then say that scores come from Q and K, while the mixture is over V.
102	
103	Key takeaway: The comparison is "an RNN must proceed through time."
104	
105	### 5. Three papers, three removed bottlenecks
106	
107	Material: <hepta-mention type="pdfCard" id="f3496232-ae4b-4916-a0ef-1230ebea48e8">Sequence to Sequence Learning with Neural Networks</hepta-mention>, <hepta-mention type="pdfCard" id="3afaa72b-1bb4-44cb-b238-ca7828432bcc">Neural Machine Translation by Jointly Learning to Align and Translate</hepta-mention>, <hepta-mention type="pdfCard" id="e9b2c428-1ef5-4574-bb49-6bd7c5a65b1c">Attention Is All You Need</hepta-mention>
108	
109	Contradiction: A model has to hand one sentence to the next, but the handoff can be one vector, a set of alignments, or a fresh mixture at every layer.
110	
111	Read: For each paper, read the first 10 PDF pages, then the experiments. In Seq2seq, stop at Section 2 and the long-sentence experiment. In Bahdanau, stop at the fixed-length vector in Section 1 and Equations (2) through (6) in Section 3. In the Transformer paper, stop at Sections 3 and 4: Scaled Dot-Product, Multi-Head, and why recurrence is removed.
112	
113	Watch for: How one fixed vector damages long sentences, how alignment lets each output look at a different position, and how self-attention removes the time loop during training.
114	
115	Check: First answer why keeping only one fixed vector fails for a 100-word sentence. Then answer why self-attention can be parallel during training, but generation still cannot look at a future word.
116	
117	Fail if: The learner says only "Seq2seq has a bottleneck, attention is better, Transformers are parallel." For the second question, do not pass an answer that misses "generation cannot see the future" or the causal mask.
118	
119	Hints: First ask whether a postcode for a whole book lets the recipient recover a page. Then point to Bahdanau Section 1 and the Transformer's recurrence discussion. Only then separate full visibility during training from seeing only already generated words during decoding.
120	
121	Key takeaway: Each paper needs its own comparison.
122	
123	### 6. Continue writing, or read both sides
124	
125	Material: <hepta-mention type="pdfCard" id="046a3f7f-2799-446f-9d11-154ef331403b">language_models_are_unsupervised_multitask_learners</hepta-mention>, <hepta-mention type="pdfCard" id="442bf465-93ea-497f-ad2e-ec0e6b741344">BERT: Pre-training of Deep Bidirectional Transformers for Language
126	  Understanding</hepta-mention>
127	
128	Contradiction: Both are called Transformers, but one is trained to continue text and the other is trained to fill masked positions.
129	
130	Read: Read the first 10 PDF pages of each. In GPT-2, find how tasks are turned into next-token prediction. In BERT, find masked language modeling and bidirectional encoding, then see how GLUE-style tasks are used as evidence.
131	
132	Watch for: The training objective, which context is visible, whether test data could have leaked into training, and what the authors admit does not work.
133	
134	Check: Why can BERT's bidirectional attention not be used directly for one-word-at-a-time generation? Say which information leaks early.
135	
136	Fail if: The learner says only "GPT is unidirectional and BERT is bidirectional." The answer must say that bidirectional encoding would reveal future tokens during autoregressive generation.
137	
138	Hints: First ask why a fill-in-the-blank exercise may look both ways, while continuing a story cannot preview the ending. Then point to BERT's masking objective and GPT-2's next-token objective. Only then say the leak is a future token, not a parameter.
139	
140	Key takeaway: Each paper's comparison must include the other paper.
141	
142	### 7. Optional: why an RNN forgets
143	
144	Material: <hepta-mention type="pdfCard" id="e07d6012-2c31-4d9f-a042-fe68547b48ae">LSTM</hepta-mention>
145	
146	Contradiction: Seq2seq in Step 5 uses LSTM. Read this only if forgetting and long-range dependence blocked you there. Otherwise skip to Step 8.
147	
148	Read: Read why the authors built it, then what the forget gate controls. Do not turn it into exercises.
149	
150	Watch for: How error vanishes over a long sequence in a plain RNN, and whether a gate keeps or drops old state.
151	
152	Check: Does LSTM mainly fix slow computation, or old information failing to reach the present? Choose one, and say why the other is not this paper's main problem.
153	
154	Fail if: The learner stops at "LSTM is the ancestor of the Transformer," or only names the gates.
155	
156	Hints: First ask whether a message breaks by the tenth person because speech is slow or because content was lost. Then point to the paper's opening on long-range dependence. Only then explain that gating gives old state a path not multiplied away at every step.
157	
158	Key takeaway: This step is optional and can be skipped if LSTM is not a blocker.
159	
160	### 8. Remembered, or merely prompted
161	
162	Material: <hepta-mention type="videoCard" id="84cee451-84bd-4645-b4bf-4a2aafe4621f">How might LLMs store facts | Deep Learning Chapter 7</hepta-mention>, then return to <hepta-mention type="pdfCard" id="d0629059-7655-4d61-a341-bb92d68bd0cf">Hands-On-Large-Language-Models</hepta-mention>
163	
164	Contradiction: A correct answer may be stored in the weights, or it may have been pulled out by this particular prompt.
165	
166	Read: Watch the whole video. Then read Chapter 6, printed pages 236–278.
167	
168	Watch for: A fact may live in the weights. Prompting, step-by-step reasoning, sampling several times, and output checks all apply pressure at use time. Fluency does not make an experiment valid.
169	
170	Check: The same question gets a wrong answer when phrased differently. Is that closer to "the fact is not in the weights" or "this prompt did not elicit what was stored"? What comparison would separate them?
171	
172	Fail if: The learner says only "write a better prompt" or "sample more than once" without a comparison that separates memory from prompt effect.
173	
174	Hints: First ask whether a person who fails only after rephrasing has a memory problem or a question problem. Then point to the Chapter 6 examples that change prompts and check outputs. Only then say that a use-time trick does not establish what was seen in training.
175	
176	Key takeaway: The comparison is another phrasing or another check of the same question.
177	
178	### 9. Retrieved is not supported
179	
180	Material: <hepta-mention type="pdfCard" id="d0629059-7655-4d61-a341-bb92d68bd0cf">Hands-On-Large-Language-Models</hepta-mention>
181	
182	Contradiction: Retrieval can return similar text while the answer is still not supported by that text.
183	
184	Read: Chapter 8, printed pages 280–358. Read semantic search before RAG and evaluation.
185	
186	Watch for: Similar, relevant, and sufficient to support an answer are three different relations.
187	
188	Check: Design a check that catches "the retrieved passage ranks high, but the answer does not follow from it." Saying "search again" is not a design.
189	
190	Fail if: The learner treats vector similarity as correctness, or says only "a citation is enough."
191	
192	Hints: First ask how finding a book on a similar topic differs from finding the passage that supports one sentence. Then point to the Chapter 8 search-evaluation section. Only then separate retrieval score from answer support.
193	
194	Key takeaway: The failure must be a case where retrieval succeeds and the answer still fails.
195	
196	### 10. A map of post-training
197	
198	Material: <hepta-mention type="pdfCard" id="d0629059-7655-4d61-a341-bb92d68bd0cf">Hands-On-Large-Language-Models</hepta-mention>
199	
200	Contradiction: A model that can continue text is not a model that follows a preference. The extra training changes something specific.
card "AI Research Learning Order" [0a9c1bb7-c814-4f73-8307-d5535350fe33] 541 lines
201	
202	Read: Chapter 12, printed pages 487–533. Build the difference among SFT, preference tuning, RLHF, and DPO before getting stuck in code.
203	
204	Watch for: Whose demonstration is being imitated, which two outputs a preference compares, and which step disappears between a reward model and direct preference learning.
205	
206	Check: SFT sees one target answer. Preference learning sees which of two answers is better. Why can these objectives not replace each other?
207	
208	Fail if: The learner calls SFT, RLHF, and DPO all "making the model obedient" without saying how their data differ.
209	
210	Hints: First ask whether copying a model essay and choosing the better of two essays ask the teacher to judge the same thing. Then point to the data used by the three methods in Chapter 12. Only then say that RLHF adds a reward model and DPO tries to remove it.
211	
212	Key takeaway: The comparison is "pretraining only."
213	
214	### 11. Where preferences come from
215	
216	Material: <hepta-mention type="pdfCard" id="d66b28e9-192d-4d57-bb24-bebc7c2d7935">Training language models to follow instructions with human feedback</hepta-mention>, <hepta-mention type="pdfCard" id="685c5bea-110a-4a3c-9373-ac0a242c35f9">Constitutional AI: Harmlessness from AI Feedback</hepta-mention>, <hepta-mention type="pdfCard" id="537957f1-ec1d-4dbc-9d62-7e8377d5c4dc">arXiv Query: search_query=&amp;amp;id_list=2305.18290&amp;amp;start=0&amp;amp;max_results=10</hepta-mention>
217	
218	Contradiction: "More human" actually means one particular preference signal. Who produces that signal decides whose preferences the model learns.
219	
220	Read: InstructGPT, first 20 PDF pages. Constitutional AI, the body, focusing on how principles produce critiques and revisions. DPO, first 10 PDF pages, focusing on how it avoids training a reward model and then running RL.
221	
222	Watch for: Who supplies the preference, how it becomes a training signal, and whether the evaluation can represent people who were not annotators.
223	
224	Check: Why can InstructGPT's preferences not be called everyone's preferences? After DPO removes the reward model, what extra assumption does it add?
225	
226	Fail if: The learner says only "RLHF uses human feedback, CAI uses AI feedback, DPO is simpler." The answer must reach the gap between annotators and everyone, plus DPO's preference data and modeling assumption.
227	
228	Hints: First ask whether ten reviewers' ranking can be written as what users prefer. Then point to InstructGPT's annotation process and DPO's abstract criticism of RLHF. Only then separate preference source, reward model, and policy update.
229	
230	Key takeaway: Give each paper its own comparison. Do not merge them into an alignment timeline.
231	
232	### 12. An agent is not a longer prompt
233	
234	Material: <hepta-mention type="pdfCard" id="2827091d-b731-459b-941e-187b5bd4cfaf">AI-Agents-in-Depth-zh-TW</hepta-mention>
235	
236	Contradiction: A model that only speaks sees and acts inside the prompt. Once it sees external state and takes external actions, the shape of failure changes.
237	
238	Read: Chapters 1 to 6, printed pages 7–188. Finish Chapter 6 before trusting the architectural claims that come before it.
239	
240	Watch for: What the model, context, and tools each do; how a task is specified, how a score is computed, what happens when one piece is removed, and what failure looks like.
241	
242	Check: An agent calls tools for three turns and still answers wrong. Give a scoring method that separates "wrong tool," "tool result ignored," and "the grader itself is wrong."
243	
244	Fail if: The learner says only "an agent is an LLM plus tools" or "we need evaluation" without an observable failure classification.
245	
246	Hints: First ask whether running the wrong errand, running the right errand but ignoring the result, and recording the score wrong are the same error. Then point to the evaluation loop in Chapter 6. Only then map the three failures to context, tool output, and grader.
247	
248	Key takeaway: The failure must be one concrete task, not "agents are sometimes unstable."
249	
250	### 13. Told to use tools, or trained to choose them
251	
252	Material: <hepta-mention type="pdfCard" id="1141b567-7181-4111-8daf-2f58f61a4f43">arXiv Query: search_query=&amp;amp;id_list=2210.03629&amp;amp;start=0&amp;amp;max_results=10</hepta-mention>, <hepta-mention type="pdfCard" id="9da7dc70-0f07-426e-a8c4-68d786002d47">arXiv Query: search_query=&amp;amp;id_list=2302.04761&amp;amp;start=0&amp;amp;max_results=10</hepta-mention>
253	
254	Contradiction: A tool can be requested in a prompt, or the model can be trained to decide when to call it. Those claims need different evidence.
255	
256	Read: For both papers, read the abstract, method, experiments, and discussion first. Skip appendices on the first pass.
257	
258	Watch for: ReAct interleaves reasoning and action. Toolformer decides which API to call, when to call it, what arguments to pass, and how to insert the result into later token prediction.
259	
260	Check: If the intermediate reasoning trace is removed, what remains of ReAct? If Toolformer's self-supervised signal rewards only "a tool was called," what bad behavior does it learn?
261	
262	Fail if: The learner summarizes both as "LLMs that use tools" without separating prompt format from training signal.
263	
264	Hints: First ask how requiring a written reason at every step differs from a student deciding when to open a dictionary. Then point to each abstract's prompt or training method. Only then name bad behavior: calling tools pointlessly, ignoring the returned observation, or calling only to gain the reward.
265	
266	Key takeaway: Do not stop by comparing both only with a model that has no tools. State how the two papers differ from each other.
267	
268	### 14. Compute, state, and waiting
269	
270	Material: <hepta-mention type="pdfCard" id="953fab3a-78c6-4b62-884c-ee5f4890373b">AI-Infra-Book-zh-TW</hepta-mention>
271	
272	Contradiction: Adding one loss term in a paper can mean adding data, state, communication, and waiting in a system.
273	
274	Read: Chapters 1 to 3, printed pages 1–105. Then selected reading in Chapters 8 to 10, printed pages 309–439. Skip Chapters 4 to 7 unless you are doing systems research.
275	
276	Watch for: How compute, parameters, and context state create resource demand, and how request length, multi-turn calls, and training change waiting time.
277	
278	Check: Why do a short reply and reading a long document create different resource demand for the same model? Name at least one difference in compute or context state.
279	
280	Fail if: The learner says only "long text is slower" or "GPUs are expensive" without connecting the slowdown to compute, state, or waiting.
281	
282	Hints: First ask whether one cashier is slower with a full cart because there are more scans or because the counter has limited space. Then point to the estimation language in Chapters 1 to 3. Only then separate stored parameter cost, this request's context state, and batching or waiting.
283	
284	Key takeaway: The comparison is "counting parameters only."
285	
286	### 15. Rewrite the claim, with no new material
287	
288	Material: Return to the papers from Steps 5, 6, 11, and 13. Open no new paper.
289	
290	Contradiction: Authors' stated conclusions are often slightly stronger than what the experiment actually measures.
291	
292	Read: Reread only each paper's experiments and limitations.
293	
294	Watch for: Whether the comparison is fair, whether the metric measures the claim, and whether failures are hidden.
295	
296	Check: Pick one paper and rewrite its claim more narrowly. Your version must remove one inference the experiment did not measure.
297	
298	Fail if: The rewrite only changes wording and does not narrow the scope.
299	
300	Hints: First ask whether a score report proves that someone can do research or only that they can take this kind of test. Then point to what that paper's experiment actually compares. Only then identify an overreaching inference, while the learner still rewrites it.
301	
302	Rewrite goal: For each paper, state strictly what the experiment proves and remove inferences not directly measured.
303	
304	## After the main line
305	
306	These are not the next step. Open one only when the goal requires it.
307	
308	- <hepta-mention type="pdfCard" id="d0629059-7655-4d61-a341-bb92d68bd0cf">Hands-On-Large-Language-Models</hepta-mention>, Chapters 4 and 5, printed pages 160–233: read only for classification, clustering, or topic modeling.
309	
310	- Same book, Chapter 7 before about printed page 280, plus Chapters 9 to 11: after Step 10, read for advanced generation, images, or fine-tuning. Chapter 7 may supplement tool use, but it does not replace Step 12.
311	
312	- <hepta-mention type="pdfCard" id="2827091d-b731-459b-941e-187b5bd4cfaf">AI-Agents-in-Depth-zh-TW</hepta-mention>, Chapters 7 to 10, from printed page 189: post-training, self-improvement, multimodality, and multiple agents.
313	
314	- <hepta-mention type="pdfCard" id="953fab3a-78c6-4b62-884c-ee5f4890373b">AI-Infra-Book-zh-TW</hepta-mention>, Chapters 4 to 7 and 11 to 12: only for systems research.
315	
316	- <hepta-mention type="pdfCard" id="36a65086-07d3-455a-9c76-ec38ef9b737b">Speech and Language Processing</hepta-mention>: dictionary for words, sentences, and discourse. Not part of the main line.
317	
318	- <hepta-mention type="pdfCard" id="bfcbeeeb-ab24-410f-a72f-e70e9fb5efb8">language_understanding_paper</hepta-mention>: GLUE is a benchmark collection, not a new model. When reading BERT or comparing language-understanding benchmarks, read the abstract and experiments, then ask whether each task measures what its name says.
319	
320	## Math and ML references
321	
322	Open one book at a time, and only the section that is blocking you.
323	
324	- <hepta-mention type="pdfCard" id="35923e2a-9d53-464d-8ef8-203d9438ad7f">Ed 5, Gilbert Strang - Introduction to Linear Algebra (2016, Wellesley-Cambridge Press)</hepta-mention>: the main reference for Step 3. Vectors, matrices, least squares, eigenvalues, SVD.
325	
326	- <hepta-mention type="pdfCard" id="0471d689-b157-4e17-afdd-e93a876c7b8b">a_first_course_in_probability</hepta-mention>: conditional probability, expectation, variance, limit theorems.
327	
328	- <hepta-mention type="pdfCard" id="a5eb77a7-b074-4470-8d67-1e8995787f3d">Calculus Early Transcendentals 9th Edition Metric Edition by James Stewart, Daniel Clegg, Saleem Watson</hepta-mention>: gradients, integrals, and extrema, only when stuck.
329	
330	- <hepta-mention type="pdfCard" id="a114a9a4-b6dd-4b63-8edb-56321c6b406f">goodfellow2016deep_learning</hepta-mention>: Chapters 2–5, 8, and 11. Linear algebra, probability, optimization, overfitting, experiments.
331	
332	- <hepta-mention type="pdfCard" id="c2ad4f02-8a34-4805-9122-90e0e146eb2e">Bishop-Pattern-Recognition-and-Machine-Learning-2006</hepta-mention> or <hepta-mention type="pdfCard" id="1074db65-1ecc-48a7-b0fe-a2bc019868cf">ML Machine Learning-A Probabilistic Perspective</hepta-mention>: choose one for a statistical view of ML. Do not read both from the beginning.
333	
334	- <hepta-mention type="pdfCard" id="dcd0eefb-4e57-48d1-a0a9-d46d79050071">The Elements of Statistical Learning</hepta-mention>: bias, variance, and statistical learning.
335	
336	- <hepta-mention type="pdfCard" id="a4cb1e69-a972-4458-a21e-b9de163dda0a">Data Mining</hepta-mention> and <hepta-mention type="pdfCard" id="eb14a9b2-6fb0-45e1-9331-ed6c15d18223">Mining-of-Massive-Datasets</hepta-mention>: only for data mining or data at massive scale.
337	
338	## Branch A: Vision and OCR
339	
340	Enter only after Step 6. The order is old pipeline, convolution, training without presegmented characters, then end-to-end.
341	
342	### A1. Old OCR segments first
343	
344	Material: <hepta-mention type="pdfCard" id="617e73f6-92f7-4ab9-8c7a-26c023507da5">An Overview of the Tesseract OCR Engine</hepta-mention>
345	
346	Contradiction: Before recognizing a character, the system has to decide where the character is.
347	
348	Check: In a Tesseract-style pipeline, which stage segments and which stage recognizes? Which stage do later deep models claim to remove?
349	
350	Fail if: The learner says only "traditional methods are older."
351	
352	Hints: First ask who decides the cuts when recognition happens after cutting rather than across a whole line. Then point to the paper's system flow. Only then name segmentation and recognition as separate stages.
353	
354	### A2. What the CNN actually won with
355	
356	Material: <hepta-mention type="pdfCard" id="de43e52f-e953-4cfc-9ec8-828dd8f81e45">ImageNet Classification with Deep Convolutional Neural Networks</hepta-mention>
357	
358	Contradiction: The architecture diagram is easy to draw, but the win may come from data, depth, and regularization, not from the name "convolution."
359	
360	Check: If depth, data scale, or dropout is removed, can this paper's result still stand? What does the paper actually show?
361	
362	Fail if: The learner says only "CNNs are better for images."
363	
364	Hints: First ask whether changing the field or changing the shoes better explains a win. Then point to the comparisons that vary depth and dropout. Only then limit the conclusion to the factors the paper actually ablates.
365	
366	### A3. The source of convolution and gradient learning
367	
368	Material: <hepta-mention type="pdfCard" id="ec6ed38f-e940-4596-89f0-07b42b88a546">Gradient-Based Learning</hepta-mention>
369	
370	Contradiction: Document recognition had already connected feature learning and classification in one gradient-trained system.
371	
372	Read: Treat this as background. Find the source of convolution and gradient-based learning. Do not turn it into a problem set.
373	
374	Check: What is this paper doing earlier than A2? Do not describe it as a copy of ImageNet.
375	
376	Fail if: The learner mixes its authors, task, or period with AlexNet.
377	
378	Hints: First ask who first trained the whole pipeline together. Then point to the title and opening task. Only then say this is document recognition, not the ImageNet competition paper.
379	
380	### A4. Training without cut characters
381	
382	Material: <hepta-mention type="pdfCard" id="1a6a8c82-ed62-46b2-b7b5-d9f0a1ac43bf">Connectionist Temporal Classification: Labelling Unsegmented Sequence Data with Recurrent Neural Networks</hepta-mention>
383	
384	Contradiction: When the number of output characters does not line up with input time steps, supervision still has to be assigned.
385	
386	Check: Does CTC fix "the classifier is inaccurate" or "you do not know which input span matches each character"?
387	
388	Fail if: The learner says only "CTC is used for speech or OCR."
389	
390	Hints: First ask how you score a recording when nobody has pre-cut the characters. Then point to the paper's unsegmented sequence setting. Only then say the alignment is summed over, not labeled in advance.
391	
392	### A5. Convolution, RNN, and CTC together
393	
394	Material: <hepta-mention type="pdfCard" id="0fc853e0-b1d6-4217-bd67-661e921d64e0">An End-to-End Trainable Neural Network for Image-based Sequence
395	  Recognition and Its Application to Scene Text Recognition</hepta-mention>
396	
397	Contradiction: End-to-end does not become correct by doing less. It moves responsibility for segmentation into the model.
398	
399	Check: Compared with A1, which explicit stage does this paper remove? Where does that stage's error reappear?
400	
card "AI Research Learning Order" [0a9c1bb7-c814-4f73-8307-d5535350fe33] 541 lines
401	Fail if: The learner says only "end-to-end is better" and cannot connect it to Tesseract's segmentation.
402	
403	Hints: First ask who bears the cost after the person who cuts characters is removed. Then point to convolution, the sequence model, and CTC. Only then say the error moves from a segmentation stage into the whole feature sequence.
404	
405	## Branch B: Reinforcement learning
406	
407	Enter after Step 11. Agent post-training, and Infrastructure Chapters 3 and 10, all run into RL.
408	
409	### B1. Correct the present with the next prediction
410	
411	Material: <hepta-mention type="pdfCard" id="cef845d1-e637-4a09-a0c5-d66427d0374f">Learning to Predict by the Methods of Temporal Differences</hepta-mention>
412	
413	Contradiction: Learning uses the gap between successive predictions before the episode has ended.
414	
415	Check: Is the temporal-difference error a comparison with the final outcome, or with the next prediction?
416	
417	Fail if: The learner says only "TD is a kind of reinforcement learning."
418	
419	Hints: First ask how you know a study step was useful before the exam ends. Then point to the title and prediction error. Only then say the update comes from neighboring predictions.
420	
421	### B2. Q-learning learns control
422	
423	Material: <hepta-mention type="pdfCard" id="38af283c-ce88-4ffc-8a2e-235f977aec81">Technical Note Q-Learning</hepta-mention>
424	
425	Contradiction: The policy that collects data can differ from the policy being learned, but only under conditions.
426	
427	Check: Why can Q-learning learn from data not collected by its current policy? Under what assumption does that convergence claim hold?
428	
429	Fail if: The learner recites the update but cannot state the off-policy setting and convergence assumption.
430	
431	Hints: First ask whether records of other people's games can teach your own move. Then point to the technical note's convergence conditions. Only then say it learns action values, not a memorized policy.
432	
433	### B3. Learn the action directly
434	
435	Material: <hepta-mention type="pdfCard" id="e46bdf24-3aaa-448f-9c1d-17a65a2c5666">Simple Statistical Gradient-Following Algorithms for Connectionist Reinforcement Learning</hepta-mention>
436	
437	Contradiction: One method learns what each action is worth. Another learns the probability of taking the action.
438	
439	Check: What do REINFORCE and Q-learning each learn? Do not end with "both are RL."
440	
441	Fail if: The learner cannot separate value from policy.
442	
443	Hints: First ask whether remembering a score for each move, or practicing the frequency of moves, is the policy. Then point to the paper's gradient-following setup. Only then compare it with B2.
444	
445	### B4. Does the gradient survive function approximation?
446	
447	Material: <hepta-mention type="pdfCard" id="6e73399c-da4e-447c-95dd-037aaf65aace">Policy Gradient Methods for Reinforcement Learning with Function Approximation</hepta-mention>
448	
449	Contradiction: A result for a table does not automatically remain true after a neural network replaces the table.
450	
451	Check: After function approximation is introduced, which policy-gradient conclusion still holds, and which one cannot be reused unchanged?
452	
453	Fail if: The learner says only "approximate Q with a neural network" and never reaches the policy-gradient condition.
454	
455	Hints: First ask which proof breaks when a small lookup table becomes a function that can guess wrong. Then point to the paper's function-approximation setting. Only then limit the conclusion to the setting the authors prove.
456	
457	### B5. The action is continuous
458	
459	Material: <hepta-mention type="pdfCard" id="dabd9c8a-6035-4c61-b268-9c1e3e924e80">Continous Control With Deep Reinforcement Learning</hepta-mention>
460	
461	Contradiction: When the action is not a few discrete buttons, all action values cannot be listed.
462	
463	Check: What makes directly choosing the maximum Q difficult when actions are continuous?
464	
465	Fail if: The learner says only "DDPG is for robots." The card title misspells "continuous"; do not follow that spelling.
466	
467	Hints: First ask how you find the best steering angle when the wheel is not two buttons. Then point to the paper's continuous-control setting. Only then say it needs an actor that outputs a continuous action.
468	
469	### B6. Many learners at once
470	
471	Material: <hepta-mention type="pdfCard" id="796e69db-4078-4482-b780-7ae1fcb182ea">Asynchronous Methods for Deep Reinforcement Learning</hepta-mention>
472	
473	Contradiction: One environment collects experience too slowly, but many parallel updates can make learning unstable.
474	
475	Check: Does asynchronous updating address sample collection, stability, or both? What exactly does the paper parallelize?
476	
477	Fail if: The learner says only "A3C is faster."
478	
479	Hints: First ask whether several interns working together speed up case collection or note-taking. Then point to asynchronous actors. Only then separate parallel sampling from stable updates.
480	
481	### B7. What PPO's clip limits
482	
483	Material: <hepta-mention type="pdfCard" id="786b6d4a-ab8f-4e06-bcd7-5bcbc71bc0cb">Proximal Policy Optimization Algorithms</hepta-mention>
484	
485	Contradiction: One large policy update can destroy something the model had already learned.
486	
487	Check: Does PPO's clip limit the reward, the parameters, or the gap between new and old policies? An answer that says parameters must still identify the ratio being clipped.
488	
489	Fail if: The learner says only "PPO is the RL algorithm used in RLHF."
490	
491	Hints: First ask why a teacher limits how much of an essay may change in one revision. Then point to the clipped objective. Only then say the clipped quantity is a policy ratio, not the name of the loss.
492	
493	### B8. Maximum entropy
494	
495	Material: <hepta-mention type="pdfCard" id="8277d6d8-264e-483f-bbe6-cc8ff95f1b60">Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor</hepta-mention>
496	
497	Contradiction: Chasing reward alone can make a policy certain too early, and exploration dies.
498	
499	Read: Read this paper. Skip the Applications paper for now.
500	
501	Check: Does maximum entropy add reward for "the score is higher," or for "keeping several actions when their scores are similar"?
502	
503	Fail if: The learner calls SAC another PPO and never reaches entropy.
504	
505	Hints: First ask why two equally good routes should not collapse forever onto the first one. Then point to maximum entropy. Only then say entropy rewards a policy for not collapsing too early.
506	
507	### B9. Playing against itself
508	
509	Material: <hepta-mention type="pdfCard" id="ec4ac396-e5dc-4917-9e32-087587bca4e6">Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm</hepta-mention>
510	
511	Contradiction: Without human game records, search and self-play can create a training signal. That signal is not a language preference.
512	
513	Check: Why can AlphaZero's evaluation not directly prove that a language model will improve itself? What kind of verifiable win is missing?
514	
515	Fail if: The learner says only "this can be applied to LLMs" without saying that the game has explicit rules and outcomes.
516	
517	Hints: First ask how you know who won a game, then how you know who won an essay. Then point to self-play and search. Only then identify what does not transfer to language models.
518	
519	## Branch C: Research judgment
520	
521	Start only after Step 15. Do not add a new topic.
522	
523	### C1. Narrow the claim
524	
525	Pick one main-line paper and rewrite its claim using only the experiment section. Passing requires naming something the authors did not measure. Rewording alone does not pass.
526	
527	### C2. Do not turn three preference papers into a timeline
528	
529	Compare InstructGPT, Constitutional AI, and DPO: who supplies the preference, how it enters the model, and where it can be unstable. The difference must be an assumption, not a publication date.
530	
531	### C3. Add a failure test the authors did not run
532	
533	Using Chapter 6 of the Agent book, add one failure test for ReAct or Toolformer. It must target a wrong tool, an ignored observation, or multi-turn cost. "Test a few more examples" does not pass.
534	
535	### C4. Post-training is not one more loss
536	
537	Using Chapters 1 to 3 of the Infrastructure book, explain why Step 11's post-training is more than another loss term. Name at least two factors among data, environment, compute, and waiting time that could change the conclusion.
538	
539	## Coverage
540	
541	All 46 whiteboard materials are in this card. The eight videos are in Steps 0, 1, 4, and 8. Papers and books are in the main line, Branch A, Branch B, or the reference section. Nothing is left outside the card.

## Note 2: Course Roadmap

- id: `879713f7-2ff2-41a6-be63-c1acab3d77fd`
- created: 2026-11-23T14:10:00.595Z
- last_edited: 2026-11-23T14:10:00.595Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Course Roadmap" [879713f7-2ff2-41a6-be63-c1acab3d77fd] 196 lines
--- Databases ---
none
1	# Course Roadmap
2	
3	> **Source:** [AI Research Learning Order: Main line](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=13-19)
4	>
5	> This curriculum outline establishes the ten-topic progression from next-token probabilities to autonomous agents and serving systems, showing how each successive milestone resolves a core architectural bottleneck.
6	
7	Every time you call an API endpoint for an LLM, inspect a streaming response, or construct a retrieval-augmented generation (RAG) pipeline, you interact with one of the most remarkable artifacts of modern engineering. You pass in a string of text, and within milliseconds, tokens stream back with syntactic precision, semantic coherence, and often what appears to be reasoned deduction. It writes database queries, solves code errors, and translates natural language into structured API calls.
8	
9	Yet beneath that capability lies an unsettling contradiction. The exact same system that generates elegant code can suddenly invent non-existent library flags, fail at basic counting, hallucinate citations, or make confident claims that are factually absurd. 
10	
11	If you view the model purely from the outside—as a black-box API—this behavior feels erratic. Why does adding two seemingly irrelevant sentences to a system prompt completely shift the quality of the response? Why can a model solve a difficult coding problem, but stumble when tracking state across a multi-turn conversation?
12	
13	The answer is neither magic nor mysterious failure. It stems entirely from a single, foundational principle: **what the model was actually built and trained to do**.
14	
15	---
16	
17	## The Core Question: What Is an LLM Predicting?
18	
19	To evaluate AI research papers, build resilient agentic systems, and see past industry hype, you must anchor yourself to one central question: **what is an LLM actually predicting?** [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=13)
20	
21	At its mathematical core, a modern Large Language Model is not a knowledge retrieval engine, a database of facts, or an artificial reasoning mind. It is a **next-token prediction** function. Given an arbitrary prefix of text, its sole objective is to assign a probability distribution over a finite vocabulary of possible next pieces of text (tokens). It computes:
22	
23	$$
24	P(\text{next token} \mid \text{preceding tokens})
25	$$
26	
27	Every emergent capability—from writing Python functions to role-playing as an expert tutor—is a byproduct of optimizing this single probability distribution across petabytes of text. The model is trained to minimize the difference between its predicted probabilities and the actual tokens appearing in real human data.
28	
29	This basic fact introduces the central tension of modern AI:
30	
31	- **Optimization for probability is not optimization for truth.** A statement that is statistically likely in natural text is often true, but language also contains fiction, rhetorical flourish, common myths, and contradictions. An LLM predicts what text typically comes next in a given context, not what is objectively verifiable in reality. [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=19)
32	
33	- **Coherence does not equal reasoning.** A model can generate syntactically flawless explanations of quantum mechanics because that syntactic pattern was heavily reinforced during training, even if it has no persistent internal world model or capacity to check its own logical consistency.
34	
35	Once you realize that an LLM is a script-continuation machine, you can begin to demystify both its successes and its failures. The entire arc of AI research over the past decade—from the earliest recurrent networks to modern agent frameworks—is the story of identifying the limitations of this mechanism and inventing architectural, algorithmic, and systems solutions to overcome them.
36	
37	---
38	
39	## The 10-Topic Journey: A Chain of Removed Bottlenecks
40	
41	Research progress in AI does not happen randomly. It follows a logical chain where each breakthrough addresses a specific bottleneck left behind by the previous system. Over the course of this curriculum, we will follow that chain step by step. [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=13-19)
42	
43	### Topic 0 & 1: Next-Word Prediction and Training Foundations
44	
45	Before examining multi-billion-parameter systems, we open the box of a basic neural network. How can adjusting numbers in an array allow a computer to recognize patterns? 
46	
47	We define what a **parameter** (weight or bias) is and see how a network transforms inputs through layers of linear and non-linear operations. We introduce the **loss function**—a single mathematical scalar that scores how incorrect the network's predictions are. We then examine **gradient descent** and **backpropagation**: the calculus-driven algorithms that calculate the exact direction and magnitude by which every parameter must be nudged to decrease the loss. 
48	
49	Understanding how parameters are adjusted during training is essential. Without it, you cannot understand why pretraining optimizes purely for likelihood, or why fine-tuning can degrade existing capabilities.
50	
51	### Topic 2: Tokens, Embeddings, and Transformers
52	
53	Computers do not compute with raw characters or words; they operate on floating-point numbers. How does raw human text become an array of numerical vectors that a machine can manipulate?
54	
55	In this topic, we unpack tokenization: the process of slicing text into subwords, characters, or bytes, along with the engineering trade-offs of vocabulary size. We examine **token embeddings**, which act as lookup tables that assign a high-dimensional vector to each token ID. We then confront the static embedding problem: in classic approaches like Word2Vec, the word "bank" in "river bank" and "investment bank" receives the exact same vector. We trace how modern architectures solve this by producing contextual embeddings, culminating in a complete forward pass through a Transformer block.
56	
57	### Topic 3: The Math That Blocks the Papers
58	
59	Many engineers who want to read AI research hit a wall of mathematical notation: dot products, projection matrices, eigenvalues, singular value decompositions (SVD), expectations, and cross-entropy losses. 
60	
61	We demystify this math by teaching it strictly as a toolkit for reading papers, rather than abstract theory. Every mathematical concept is directly mapped back to weights, shapes, and system memory:
62	
63	- A vector is a 1D tensor or array of feature activations.
64	
65	- A matrix-vector multiplication is a weighted blend of features.
66	
67	- A dot product is an unnormalized similarity score between two representations.
68	
69	- Singular Value Decomposition (SVD) and matrix rank explain why low-rank adaptation techniques like LoRA can modify massive models with minimal compute.
70	
71	By grounding linear algebra and probability in concrete system terms, you will be equipped to read equations in original papers without confusion.
72	
73	### Topic 4: Attention Step-by-Step and Three Removed Bottlenecks
74	
75	This topic covers the technical core of modern natural language processing. We study three pivotal milestones that transformed sequence processing:
76	
77	```
78	[Seq2seq: Fixed Vector Bottleneck]
79	           │
80	           ▼ (Add alignment scores across time)
81	[Bahdanau: Soft Attention Bottleneck Relieved]
82	           │
83	           ▼ (Remove recurrent loops entirely; parallelize across time)
84	[Transformer: Pure Self-Attention & Scaled Dot-Product]
85	```
86	
87	1. **Seq2seq (2014):** Compressing an entire sentence into a single, fixed-size vector created an information bottleneck that degraded performance as sentences grew longer.
88	
89	2. **Bahdanau Attention (2015):** Letting the decoder look back across all intermediate states of the input sequence via a soft alignment mechanism eliminated the fixed-vector constraint.
90	
91	3. **The Transformer (2017):** Recurrent neural networks (RNNs and LSTMs) processed tokens sequentially, creating an execution bottleneck that prevented parallel training on modern hardware. The paper *Attention Is All You Need* removed recurrence completely, replacing it with the **attention mechanism** running simultaneously across all positions.
92	
93	We will write single-head attention from scratch in NumPy, analyze the scaled dot-product formula, and explore why causal masking is required for autoregressive text generation.
94	
95	### Topic 5: GPT-2 vs. BERT: Autoregressive versus Bidirectional
96	
97	Once the Transformer architecture was established, two divergent paradigms emerged:
98	
99	- **Autoregressive models (GPT style):** Models that process text from left to right, using causal masking to predict the next token. These models excel at open-ended generation, creative completion, and zero-shot task transfer.
100	
101	- **Bidirectional models (BERT style):** Models that look at both past and future context simultaneously, using a masked language modeling objective (predicting missing tokens in the middle of a sentence). These models excel at classification, search retrieval, and extraction, but cannot naturally generate fluent, sequential text.
102	
103	We will compare these training objectives, examine what each model can and cannot see, and inspect the benchmark results from both original papers to evaluate their experimental claims critically.
104	
105	### Topic 6: Memory, Prompting, and Retrieval (RAG)
106	
107	When an LLM produces a correct factual claim, where did that information come from? 
108	
109	Engineers frequently confuse three distinct mechanisms:
110	
111	1. **Parametric memory:** Knowledge stored directly within the frozen weights of the feed-forward layers.
112	
113	2. **In-context prompting:** Information temporarily provided within the context window (such as system prompts or few-shot demonstrations).
114	
115	3. **External retrieval:** Relevant documents fetched dynamically from an external database or vector store (RAG).
116	
117	We will study how these three mechanisms interact, analyze the geometry of semantic search and dense embeddings, and explore the failure modes where a retrieved document is semantically similar to a query, yet fails to provide the factual support needed to answer it.
118	
119	### Topic 7: Post-Training: SFT, RLHF, and Direct Alignment
120	
121	A model trained solely on next-token prediction across internet text makes an erratic assistant: ask it a question, and it may reply with another question, continue the prompt as a fictional dialogue, or generate offensive text.
122	
123	To convert a base text-continuation engine into an obedient assistant, the industry developed post-training alignment pipelines:
124	
125	- **Supervised Fine-Tuning (SFT):** Demonstrating the desired behavior through human-curated question-and-answer pairs.
126	
127	- **Reinforcement Learning from Human Feedback (RLHF):** Training a separate reward model on pairwise comparisons of answers, then optimizing the generative model against that reward using Proximal Policy Optimization (PPO).
128	
129	- **Direct Preference Optimization (DPO):** Deriving an exact mathematical equivalence that optimizes the model directly on preference pairs without requiring an independent reward model.
130	
131	We will read the foundational papers behind these methods and confront the critical question: *Whose preferences are these models actually aligned to, and what trade-offs in capability does alignment introduce?*
132	
133	### Topic 8: Agents and Tool Use: Beyond Static Prompts
134	
135	An LLM constrained to its context window is fundamentally passive. It cannot look up live database entries, execute terminal commands, or observe changes in the external world.
136	
137	In this topic, we move from static prompting to active software systems:
138	
139	- The **ReAct loop** (Reasoning + Acting): interleaving thought traces, concrete action execution, and environmental observations.
140	
141	- Tool selection, structured function calling, and schema validation.
142	
143	- Agentic RAG: granting the model the autonomy to formulate search queries, judge search quality, and decide when to search again.
144	
145	- **Ablation studies** and rigorous evaluation: running systematic failure analyses to distinguish whether an agent failure was caused by the model, the context structure, or the tool interface.
146	
147	### Topic 9: Infrastructure, Compute, and Research Judgment
148	
149	In the final topic, we analyze the physical and economic constraints of AI systems:
150	
151	- Compute limits (FLOPs) vs. memory bandwidth constraints.
152	
153	- Why the prefill phase (processing the input prompt) is compute-bound and highly parallelizable, while the decoding phase (generating output tokens) is memory-bandwidth-bound and sequential.
154	
155	- The mechanics of the Key-Value (KV) cache and its memory footprint.
156	
157	- How to read empirical papers with a skeptical, scientific eye: evaluating whether baselines were fair, detecting data leakage, checking variance across seeds, and rewriting inflated marketing claims into narrow, defensible statements of fact.
158	
159	---
160	
161	## Key Terms Introduced
162	
163	As we proceed, you will encounter terms that are frequently misused in popular discussions. We will use precise definitions throughout this course:
164	
165	| Term | Technical Definition |
166	| --- | --- |
167	| **Next-token prediction** | The mathematical objective of predicting the probability distribution over a discrete vocabulary for position $t+1$, conditioned on tokens $1$ through $t$. |
168	| **Parameter** | A numerical weight or bias inside a neural network that is learned and updated via gradient descent during training. |
169	| **Loss function** | A scalar-valued function that measures the error between the model's output distribution and the ground-truth target. |
170	| **Embedding** | A dense, continuous vector representation of a discrete symbol (such as a token) in a high-dimensional space. |
171	| **Attention mechanism** | A computational block that computes dynamic, input-dependent similarity scores between queries and keys to produce a weighted sum over values. |
172	| **Autoregressive** | A generation process in which previously generated outputs are fed back into the model as inputs for subsequent prediction steps. |
173	| **Post-training alignment** | The secondary training phase (including SFT and preference tuning like RLHF or DPO) that steers a pre-trained base model to follow human instructions. |
174	| **Ablation study** | An experimental procedure where individual components or features of a system are systematically removed to measure their actual contribution to performance. |
175	
176	---
177	
178	## The Learning Contract: How We Will Work
179	
180	Because you are a backend and systems engineer who already works with LLM APIs, our pedagogical approach is tailored to your background:
181	
182	- **Direct instruction in clear B2 English:** We will not assign pre-reading homework or ask you to summarize external videos before class. Every concept will be taught directly, clearly, and sequentially, with core technical vocabulary introduced as needed.
183	
184	- **Mechanisms over superficial analogies:** Analogies are useful for forming initial visual intuition, but they are never substitutes for the actual mechanisms. We will always inspect the tensors, shapes, matrix transformations, loss objectives, and data pipelines that make the systems work.
185	
186	- **Math grounded in systems and code:** Whenever we encounter an equation, we will connect it to arrays, memory layouts, cache behavior, and hardware constraints. You will see how an abstract matrix operation translates directly to GPU execution and latency profiles.
187	
188	- **Critical verification over passive reading:** At the conclusion of every lesson, you will answer short conceptual check questions designed to test your active understanding and debug any hidden misconceptions.
189	
190	---
191	
192	## From Roadmap to Mechanism
193	
194	You now have a clear mental map of the curriculum: we begin with next-token probabilities and single-neuron updates, advance through the attention mechanism and the Transformer architecture, examine post-training alignment and tool-calling agents, and culminate in systems infrastructure and research paper critique. [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=13-19)
195	
196	In the next part, we examine the formal foundation of this entire structure: the next-token probability function, exploring how a mathematical mapping across a discrete vocabulary powers an autoregressive generation loop.

## Note 3: Next-Token Probability Function → LLM is basically the next token predict machine

- id: `f0c4c07f-65c2-44ce-9e43-dd4bae275df9`
- created: 2026-11-24T06:35:58.208Z
- last_edited: 2026-11-24T10:02:50.636Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Next-Token Probability Function → LLM is basically the next token predict machine" [f0c4c07f-65c2-44ce-9e43-dd4bae275df9] 299 lines
--- Databases ---
none
1	# <hepta-color type="text" color="yellow">Next-Token Probability Function → LLM is basically the next token predict machine</hepta-color>
2	
3	> **Source:** [Large Language Models explained briefly (00:01–01:12)](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=1.14&playbackEnd=7.14&_agentLine=1-10)
4	>
5	> The author introduces the core mechanic of modern language models through the thought experiment of a torn movie script, defining an LLM as a mathematical function that maps a text prefix to a probability distribution over all possible next words.
6	
7	When you send a message to ChatGPT, Claude, or a local model running on your laptop, the interface renders a smooth, real-time conversation. It pauses, begins typing, streams words in complete sentences, and answers complex engineering questions. The natural human reaction is to assume that the software has an internal state of intent: that it formulates a thought, decides on a conclusion, and translates that conclusion into English sentences.
8	
9	In software engineering, when a system behaves like a human agent, our first instinct is to look for the control loop, the state machine, and the data structures holding its goals. But if you open the engine bay of a modern large language model, you find no dialogue manager, no goal planner, and no database of established truths. 
10	
11	Instead, you find a single mathematical function executed repeatedly inside a `while` loop. <hepta-color type="text" color="yellow">The model does not generate an entire thought or dialogue at once; it only does one thing: given a sequence of words, it calculates the probability of what single word comes next. (what exactly is of the model)</hepta-color> Understanding how that one-step calculation creates the illusion of intelligent dialogue is the foundation of everything in modern AI.
12	
13	## The Script-Completion Machine
14	
15	To understand what the software is actually doing, consider a thought experiment introduced by Grant Sanderson (creator of 3Blue1Brown). [\[00:01\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=1.14&playbackEnd=7.14&_agentLine=1)
16	
17	Imagine you are walking down the street and discover a fragment of paper torn from a movie script. The script depicts a scene between a human operator and an advanced artificial intelligence assistant:
18	
19	```text
20	User: How do I configure a reverse proxy in NGINX?
21	AI Assistant: To set up a reverse proxy, you need to define a location block that passes
22	```
23	
24	Right at that comma and the word "passes", the page is physically ripped off. The rest of the scene is missing. [\[00:07\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=7.48&playbackEnd=16.97&_agentLine=2)
25	
26	Now suppose you have access to a machine. This machine possesses no physical body and no awareness of the real world. Its entire operational specification consists of one feature: you slide any snippet of written text into its input slot, and it computes a sensible prediction for what single word should immediately follow. [\[00:16\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=7.48&playbackEnd=16.97&_agentLine=2-3)
27	
28	<hepta-color type="text" color="yellow">How could you use this machine to read the rest of the dialogue?</hepta-color>
29	
30	1. <hepta-color type="text" color="yellow">You take the torn script as it currently stands and feed it into the input slot.</hepta-color>
31	
32	2. <hepta-color type="text" color="yellow">The machine analyzes the text and tells you that the next word is almost certainly </hepta-color><hepta-color type="text" color="yellow">`requests`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
33	
34	3. <hepta-color type="text" color="yellow">You write </hepta-color><hepta-color type="text" color="yellow">`requests`</hepta-color><hepta-color type="text" color="yellow"> at the end of your paper fragment. The script is now one word longer: </hepta-color><hepta-color type="text" color="yellow">`"...passes requests"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
35	
36	4. <hepta-color type="text" color="yellow">You take this newly expanded script and feed the entire document back into the machine.</hepta-color>
37	
38	5. <hepta-color type="text" color="yellow">The machine now predicts </hepta-color><hepta-color type="text" color="yellow">`to`</hepta-color><hepta-color type="text" color="yellow">. You write </hepta-color><hepta-color type="text" color="yellow">`to`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
39	
40	6. <hepta-color type="text" color="yellow">You feed the script back in. It predicts </hepta-color><hepta-color type="text" color="yellow">`a`</hepta-color><hepta-color type="text" color="yellow">. You write </hepta-color><hepta-color type="text" color="yellow">`a`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
41	
42	7. <hepta-color type="text" color="yellow">You repeat this procedure hundreds of times. Word by word, the dialogue between the user and the assistant reconstitutes itself on the page. </hepta-color><hepta-color type="text" color="yellow">[\[00:25\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=16.98&playbackEnd=25.496&_agentLine=3-4)</hepta-color>
43	
44	<hepta-color type="text" color="yellow">When you interact with any modern conversational AI, this is not an analogy for what happens underneath the hood—</hepta-color><hepta-color type="text" color="yellow">**this is literally what is happening**</hepta-color><hepta-color type="text" color="yellow">. </hepta-color><hepta-color type="text" color="yellow">[\[00:33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=33.38&playbackEnd=40.691&_agentLine=5)</hepta-color>
45	
46	<hepta-color type="text" color="yellow">A conversational chatbot is not a sentient entity holding an internal dialogue. </hepta-color><hepta-color type="text" color="yellow">**It is a script-completion engine**</hepta-color><hepta-color type="text" color="yellow">. When you open a chat window and submit a prompt, the application wraps your message into a pre-formatted script, sets the stage as an interaction between a user and an AI assistant, and asks a next-word prediction engine to complete the scene.</hepta-color> [\[00:56\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=47.402&playbackEnd=56.79&_agentLine=7-10)
47	
48	## The Mathematical Definition of an LLM
49	
50	Stripped of marketing terms and interface design, a <hepta-color type="text" color="yellow">Large Language Model (LLM) is a mathematical function that maps a sequence of symbols to a discrete probability distribution over a fixed set of possibilities.</hepta-color> [\[00:33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=33.38&playbackEnd=40.691&_agentLine=5-7)
51	
52	Let us define the components of this function formally, using the conventions of probability and systems engineering.
53	
54	### Vocabulary and Tokens
55	
56	<hepta-color type="text" color="yellow">Computers do not compute with raw characters or dictionary words; they compute with discrete numeric identifiers called </hepta-color><hepta-color type="text" color="yellow">**tokens**</hepta-color><hepta-color type="text" color="yellow">. </hepta-color>
57	
58	<hepta-color type="text" color="yellow">A </hepta-color><hepta-color type="text" color="yellow">**token**</hepta-color><hepta-color type="text" color="yellow"> is an atomic chunk of text. In modern systems, a token can be a whole word (such as </hepta-color><hepta-color type="text" color="yellow">`database`</hepta-color><hepta-color type="text" color="yellow">), a sub-word piece (such as </hepta-color><hepta-color type="text" color="yellow">`ing`</hepta-color><hepta-color type="text" color="yellow"> or </hepta-color><hepta-color type="text" color="yellow">`micro`</hepta-color><hepta-color type="text" color="yellow">), a punctuation mark, or even whitespace.</hepta-color> We will explore the mechanics of tokenization in Topic 2, but for now, <hepta-color type="text" color="yellow">you can think of each token as an item in a fixed lookup table.</hepta-color>
59	
60	<hepta-color type="text" color="yellow">The complete list of all distinct tokens the model knows is called its </hepta-color><hepta-color type="text" color="yellow">**vocabulary**</hepta-color><hepta-color type="text" color="yellow">, denoted by the symbol </hepta-color>$V$<hepta-color type="text" color="yellow">.</hepta-color>
61	
62	- <hepta-color type="text" color="yellow">In early models like GPT-2, the vocabulary size </hepta-color>$|V|$<hepta-color type="text" color="yellow"> was 50,257 tokens.</hepta-color>
63	
64	- <hepta-color type="text" color="yellow">In modern models like LLaMA 3, the vocabulary size </hepta-color>$|V|$<hepta-color type="text" color="yellow"> is 128,256 tokens.</hepta-color>
65	
66	- <hepta-color type="text" color="yellow">Every token </hepta-color>$v \in V$<hepta-color type="text" color="yellow"> is indexed by an integer from </hepta-color>$0$<hepta-color type="text" color="yellow"> up to </hepta-color>$|V|-1$<hepta-color type="text" color="yellow">.</hepta-color>
67	
68	Because the vocabulary $V$ is strictly finite, the set of all possible next outputs that the model could emit is bounded and known ahead of time.
69	
70	### The Model Function Signature
71	
72	Let $(x_1, x_2, \dots, x_t)$ represent a sequence of $t$ input tokens that have occurred so far. This sequence is our context (or prompt).
73	
74	An LLM is a parameterized function $f_\theta$, where $\theta$ represents the hundreds of billions of numerical weights stored in the model's checkpoint. <hepta-color type="text" color="yellow">The function takes the sequence </hepta-color>$(x_1, \dots, x_t)$<hepta-color type="text" color="yellow"> and outputs a vector of real numbers called </hepta-color><hepta-color type="text" color="yellow">**logits**</hepta-color><hepta-color type="text" color="yellow">, denoted by </hepta-color>$\mathbf{z}$<hepta-color type="text" color="yellow">:</hepta-color>
75	
76	$$
77	\mathbf{z} = f_\theta(x_1, x_2, \dots, x_t) \quad \text{where } \mathbf{z} \in \mathbb{R}^{|V|}
78	$$
79	
80	<hepta-color type="text" color="yellow">The logit vector </hepta-color>$\mathbf{z}$<hepta-color type="text" color="yellow"> has exactly one scalar score for every token in the vocabulary. If your vocabulary size </hepta-color>$|V|$<hepta-color type="text" color="yellow"> is 128,256, the output of the model's neural network is an array of 128,256 continuous numbers:</hepta-color>
81	
82	$$
83	\mathbf{z} = \begin{bmatrix} z_0 \\ z_1 \\ \vdots \\ z_{|V|-1} \end{bmatrix}
84	$$
85	
86	These raw logit values can be negative, zero, or positive, ranging from $-\infty$ to $+\infty$. <hepta-color type="text" color="yellow">They represent unnormalized confidence scores. To turn these raw numbers into valid probabilities, the model passes the vector </hepta-color>$\mathbf{z}$<hepta-color type="text" color="yellow"> through the </hepta-color><hepta-color type="text" color="yellow">**softmax**</hepta-color><hepta-color type="text" color="yellow"> function:</hepta-color>
87	
88	$$
89	P(x_{t+1} = v_i \mid x_1, \dots, x_t) = \text{softmax}(\mathbf{z})_i = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}
90	$$
91	
92	The softmax function accomplishes two critical transformations:
93	
94	1. <hepta-color type="text" color="yellow">It applies the exponential function </hepta-color>$e^{z_i}$<hepta-color type="text" color="yellow"> to each logit. Because </hepta-color>$e^u > 0$<hepta-color type="text" color="yellow"> for any real number </hepta-color>$u$<hepta-color type="text" color="yellow">, every negative or positive score is mapped to a strictly positive value.</hepta-color>
95	
96	2. <hepta-color type="text" color="yellow">It divides each exponentiated score by the sum of all exponentiated scores across the entire vocabulary.</hepta-color> <hepta-color type="text" color="yellow">**This normalizes the vector so that the elements sum strictly to **</hepta-color>$1$<hepta-color type="text" color="yellow">**.**</hepta-color>
97	
98	The result is a valid **probability distribution** over the vocabulary $V$:
99	
100	$$
101	\sum_{v \in V} P(x_{t+1} = v \mid x_1, \dots, x_t) = 1.0
102	$$
103	
104	Every single entry in this output array satisfies:
105	
106	$$
107	0 \le P(x_{t+1} = v \mid x_1, \dots, x_t) \le 1
108	$$
109	
110	### Probabilities Instead of a Single Truth
111	
112	<hepta-color type="text" color="yellow">Notice what this mathematical structure implies: </hepta-color><hepta-color type="text" color="yellow">**the model does not decide on a single truth.**</hepta-color> [\[00:40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=40.701&playbackEnd=47.392&_agentLine=6-7)
113	
114	A common misconception among developers new to AI is thinking that a query like `"The capital of France is"` causes the model to search its internal storage, locate `"Paris"`, and output `"Paris"` directly. 
115	
116	In reality, the model evaluates the sequence `["The", " capital", " of", " France", " is"]` and assigns a score to every single token in its 128,000-word dictionary simultaneously:
117	
118	| Token Index | Token String | Raw Logit ($z_i$) | Softmax Probability $P(v_i)$ |
119	| --- | --- | --- | --- |
120	| `1423` | `" Paris"` | `14.82` | `0.9421` (94.21%) |
121	| `8910` | `" the"` | `11.15` | `0.0238` (2.38%) |
122	| `341` | `" a"` | `10.80` | `0.0168` (1.68%) |
123	| `28014` | `" Lyon"` | `8.95` | `0.0026` (0.26%) |
124	| ... | ... | ... | ... |
125	| `91024` | `" banana"` | `-6.40` | `0.0000000005` |
126	
127	<hepta-color type="text" color="yellow">The model does not output a definitive fact. It outputs an array of weights reflecting how frequently each token has historically followed that context across trillions of tokens of text.</hepta-color> [\[00:47\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=47.402&playbackEnd=56.79&_agentLine=7)
128	
129	## The Autoregressive Generation Loop
130	
131	Because an LLM can only predict one token at a time, generating a multi-word sentence requires executing a loop. In machine learning, this loop is called **autoregressive generation**.
132	
133	The term comes from two roots:
134	
135	- **Auto** (Greek for *self*): The model consumes its own previous output.
136	
137	- **Regressive** (from statistics): <hepta-color type="text" color="yellow">Current values are predicted from a linear or non-linear combination of past values.</hepta-color>
138	
139	<hepta-color type="text" color="yellow">In systems engineering terms, this is an append-only event loop. Each iteration consumes the current state, runs one forward pass through the network, picks one item, appends that item to the state buffer, and triggers the next iteration.</hepta-color>
140	
141	```
142	       +---------------------------------------------+
143	       |                                             |
144	       v                                             |
145	[ Context Buffer ]                                   |
146	       |                                             |
147	       | (Token IDs: x_1, ..., x_t)                  |
148	       v                                             |
149	[ Model Forward Pass (f_theta) ]                     |
150	       |                                             |
151	       | (Raw Logits: z in R^|V|)                    |
152	       v                                             |
153	[ Softmax Layer ]                                    |
154	       |                                             |
155	       | (Probabilities: P in [0, 1]^|V|)            |
156	       v                                             |
157	[ Token Selector (Sampling / Greedy) ]               |
158	       |                                             |
159	       | Selected Token: x_{t+1}                     |
160	       +---------------------------------------------+
161	```
162	
163	### The Generation Algorithm in Code
164	
165	Here is the exact control flow of autoregressive generation, expressed in Python-like pseudocode:
166	
167	```python
168	def generate_text(model, prompt_tokens, max_new_tokens=256, eos_token_id=128001):
169	    # The context buffer begins with the caller's prompt
170	    context_buffer = list(prompt_tokens)
171	    
172	    for step in range(max_new_tokens):
173	        # 1. Forward pass: compute raw logits for the next token
174	        # Shape of logits: [1, vocabulary_size]
175	        logits = model.forward(context_buffer)
176	        
177	        # 2. Normalize logits into probabilities using Softmax
178	        probabilities = softmax(logits)
179	        
180	        # 3. Token selection: choose the next token ID
181	        # (Could pick the highest probability or sample randomly)
182	        next_token_id = select_next_token(probabilities)
183	        
184	        # 4. Check for the designated termination signal
185	        if next_token_id == eos_token_id:
186	            break
187	            
188	        # 5. Append the newly generated token back into the context buffer
189	        context_buffer.append(next_token_id)
190	        
191	        # 6. Stream the token to the client interface
192	        yield next_token_id
193	```
194	
195	### Termination Condition
196	
197	How does the loop know when to stop? Text generation cannot run infinitely; it must stop when a thought is complete. 
198	
199	<hepta-color type="text" color="yellow">The model designers introduce a </hepta-color><hepta-color type="text" color="yellow">**special control token**</hepta-color><hepta-color type="text" color="yellow"> known as the </hepta-color><hepta-color type="text" color="yellow">**EOS (End of Sequence)**</hepta-color><hepta-color type="text" color="yellow"> token (often written as </hepta-color><hepta-color type="text" color="yellow">**`<|endoftext|>`**</hepta-color><hepta-color type="text" color="yellow">** or **</hepta-color><hepta-color type="text" color="yellow">**`<|im_end|>`**</hepta-color><hepta-color type="text" color="yellow">**). During training, whenever an article, document, or dialogue turn finishes in the dataset, the EOS token is placed immediately after the final character.**</hepta-color><hepta-color type="text" color="yellow"> </hepta-color>
200	
card "Next-Token Probability Function → LLM is basically the next token predict machine" [f0c4c07f-65c2-44ce-9e43-dd4bae275df9] 299 lines
201	Over millions of examples, the model learns that when an answer reaches a natural conclusion, the probability of the EOS token shoots up to near $1.0$. If the selector chooses `eos_token_id`, the generator breaks out of the loop and terminates the request. If the model fails to emit an EOS token (for example, if it gets stuck in an infinite loop), a secondary safety guard stops generation when `step == max_new_tokens`.
202	
203	## Systems Implications for Backend Engineers
204	
205	If you build software using standard databases and microservices, you are accustomed to requests having deterministic runtime characteristics: you send a query, the database scans an index, and it returns a payload. 
206	
207	The autoregressive nature of LLMs introduces fundamentally different systems constraints that dictate how modern AI infrastructure must be built.
208	
209	### Why Streaming APIs (SSE) Exist
210	
211	When you call an API like Stripe or GitHub, the server processes your request and returns a single JSON document. If an LLM endpoint waited until the entire completion was generated before returning an HTTP response, user experience would collapse.
212	
213	Generating a single token on modern hardware (such as an NVIDIA H100) takes anywhere from $10$ to $40$ milliseconds depending on model size and quantization. If a response requires 500 tokens:
214	
215	$$
216	\text{Total Latency} = 500 \times 30\,\text{ms} = 15,000\,\text{ms} = 15\,\text{seconds}
217	$$
218	
219	<hepta-color type="text" color="yellow">No user wants to stare at a frozen spinner for 15 seconds. Because the autoregressive loop produces valid output at every single iteration, backend systems use </hepta-color><hepta-color type="text" color="yellow">**Server-Sent Events (SSE)**</hepta-color><hepta-color type="text" color="yellow"> or chunked transfer encoding. The moment Step 3 selects token </hepta-color>$x_{t+1}$<hepta-color type="text" color="yellow">, that token is serialized into a text delta and flushed down the open HTTP socket to the client.</hepta-color>
220	
221	<hepta-color type="text" color="yellow">This introduces two distinct performance metrics in AI infrastructure:</hepta-color>
222	
223	1. <hepta-color type="text" color="yellow">**Time to First Token (TTFT):**</hepta-color><hepta-color type="text" color="yellow"> How long it takes to process the initial prompt tokens </hepta-color>$[x_1, \dots, x_t]$<hepta-color type="text" color="yellow"> and emit the very first output token </hepta-color>$x_{t+1}$<hepta-color type="text" color="yellow">.</hepta-color>
224	
225	2. <hepta-color type="text" color="yellow">**Inter-Token Latency (ITL):**</hepta-color><hepta-color type="text" color="yellow"> The time spent running one iteration of the autoregressive loop to emit token </hepta-color>$x_{t+2}$<hepta-color type="text" color="yellow"> given </hepta-color>$[x_1, \dots, x_{t+1}]$<hepta-color type="text" color="yellow">.</hepta-color>
226	
227	### The Cost of Context Growth
228	
229	Notice what happens to the context buffer inside the loop:
230	
231	- Iteration 1: Process $t$ tokens $\rightarrow$ emit 1 token
232	
233	- Iteration 2: Process $t+1$ tokens $\rightarrow$ emit 1 token
234	
235	- Iteration 3: Process $t+2$ tokens $\rightarrow$ emit 1 token
236	
237	- ...
238	
239	- Iteration $K$: Process $t+K-1$ tokens $\rightarrow$ emit 1 token
240	
241	<hepta-color type="text" color="yellow">At every single step of the loop, the input sequence is longer than it was in the previous step. In naive implementations, this means the compute required per step increases as the answer grows.</hepta-color> 
242	
243	In Topic 2 and Topic 9, we will study the **KV Cache** (Key-Value Cache)—an optimization where intermediate GPU memory states from previous tokens are saved in VRAM so the server does not have to recalculate past tokens from scratch. <hepta-color type="text" color="yellow">But even with a KV cache, memory consumption grows linearly with every generated token.</hepta-color> The autoregressive loop is memory-bandwidth bound: the model must stream hundreds of billions of weight bytes from GPU memory into the compute cores just to emit one single token ID.
244	
245	### Chat Templates: Scaffolding the Script
246	
247	Because an LLM is purely a next-token predictor, it has no native understanding of "User" and "Assistant". If you pass a raw string like:
248	
249	`"Tell me a joke."`
250	
251	The model might treat it as the opening line of a novel, or a search query, and complete it with:
252	
253	`" said the boy to his grandfather on a cold winter night."`
254	
255	That is a completely valid text continuation! To force the model to behave like an assistant, conversational systems wrap user messages in a structured **chat template** before passing them to the tokenizer.
256	
257	For instance, the ChatML standard formats the prompt as a simulated multi-turn script:
258	
259	```text
260	<|im_start|>system
261	You are a helpful programming assistant.<|im_end|>
262	<|im_start|>user
263	How do I parse JSON in Python?<|im_end|>
264	<|im_start|>assistant
265	```
266	
267	Look closely at the final line of that prompt: `<|im_start|>assistant\n`. 
268	
269	The prompt intentionally ends right where the assistant's speech begins. When this formatted string is fed into the next-token probability function, the highest-probability continuation is no longer dialogue banter; it is text that sounds like a helpful response to the JSON question. [\[01:02\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=56.8&playbackEnd=62.03&_agentLine=8-10)
270	
271	The entire modern "chat agent" experience is built by standardizing the script formatting around an underlying completion engine.
272	
273	## Core Terminology
274	
275	To communicate clearly when reading papers or debugging inference systems, you must know these foundational terms:
276	
277	- **Token:** The atomic unit of text processed by a language model. It can represent a word, part of a word, or punctuation.
278	
279	- **Vocabulary (**$V$**):** The fixed, pre-defined dictionary of all unique tokens the model is capable of reading and generating. Its size is denoted $|V|$.
280	
281	- **Logits (**$\mathbf{z}$**):** The raw, unnormalized scalar outputs produced by the final layer of the neural network, with one score per vocabulary token.
282	
283	- **Softmax:** The mathematical function that normalizes raw logits into a valid probability distribution where each value is between $0$ and $1$, and all values sum to $1$.
284	
285	- **Probability Distribution:** A vector of length $|V|$ assigning a likelihood score to every possible token for the next position.
286	
287	- **Autoregressive Loop:** The iterative generation process where the model's output token at step $t$ is appended to the input buffer to become part of the prompt for step $t+1$.
288	
289	- **EOS (End of Sequence) Token:** A designated control token that signals to the runtime environment that generation is complete and the loop should stop.
290	
291	- **Chat Template:** A structured text format using special delimiter tokens to structure multi-turn interactions (system, user, assistant) into a single continuous script for the model to complete.
292	
293	## From Probabilities to Generated Text
294	
295	You now have a clear mental model of what an LLM does at runtime: it is a deterministic mathematical function mapping a sequence of input tokens to a vector of probabilities over a finite dictionary, executed repeatedly inside an append-only loop. Every human-like interaction with a chatbot is built entirely on top of this single-step prediction primitive.
296	
297	<hepta-color type="text" color="yellow">However, this architecture presents an immediate puzzle: if the model is a deterministic mathematical function running fixed matrix multiplications over fixed input weights, why does submitting the exact same prompt twice to an LLM produce two different answers? In Part 2, we will look at sampling strategies, </hepta-color><hepta-color type="text" color="yellow">**why greedy selection produces unnatural and repetitive text, and how the temperature setting controls randomness across the probability vector.**</hepta-color>
298	
299

## Note 4: Why Answers Differ

- id: `c361bae7-9b1e-45d1-a237-61b8c5a9f49c`
- created: 2026-11-24T10:04:35.528Z
- last_edited: 2026-11-24T14:11:45.890Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Why Answers Differ" [c361bae7-9b1e-45d1-a237-61b8c5a9f49c] 353 lines
--- Databases ---
none
1	# Why Answers Differ
2	
3	> **Source:** [Large Language Models explained briefly](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=67.16&playbackEnd=76.204&_agentLine=10-12)
4	>
5	> The author explains that text generation appears significantly more natural when the sampling process introduces controlled randomness by choosing less likely words, showing why a purely deterministic model yields different answers on identical prompts.
6	
7	<hepta-color type="text" color="yellow">You deploy an LLM application to production. You write a strict prompt, pass in identical user input, and trigger the request twice in a row. The first response delivers a crisp, elegant paragraph. The second delivers completely different sentence structures, alternative vocabulary, or even a different line of reasoning.</hepta-color>
8	
9	If you treat the model as a black box, it appears sentient, whimsical, or moody. If you treat it as software, this variability seems like a bug: in traditional backend architecture, a pure function given identical inputs produces identical outputs. <hepta-color type="text" color="yellow">Why would a massive network of linear algebra calculations change its mind between two identical HTTP requests?</hepta-color>
10	
11	The answer reveals a fundamental design split in modern language systems. The neural network itself is completely deterministic. <hepta-color type="text" color="yellow">The variation you observe does not originate inside the neural network's weights or its forward calculations; </hepta-color><hepta-color type="text" color="yellow">**it is injected intentionally by the decoding algorithm**</hepta-color><hepta-color type="text" color="yellow"> that sits outside the model.</hepta-color>
12	
13	---
14	
15	## The Core Paradox: A Deterministic Function in a Random Wrapper
16	
17	To understand why completions diverge, we must clearly separate the model from the inference loop that invokes it. 
18	
19	Recall from our previous discussion that a language model is a mathematical function:
20	
21	$$
22	f_\theta([x_1, x_2, \dots, x_t]) \to \mathbf{z} \to \mathbf{p}
23	$$
24	
25	The model possesses fixed parameters $\theta$ (its weights and biases). It takes a sequence of token IDs $[x_1, x_2, \dots, x_t]$ as input. The forward pass pushes these numbers through embedding tables, dozens of attention blocks, and linear layers. At the very end of this computation graph, the model emits an unnormalized vector of real numbers called **logits**, denoted as $\mathbf{z} \in \mathbb{R}^{|V|}$, where $|V|$ represents the size of the vocabulary.
26	
27	When you pass the vector $\mathbf{z}$ through the **softmax** function, it converts raw logits into a valid probability distribution $\mathbf{p}$:
28	
29	$$
30	p_i = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}
31	$$
32	
33	Every entry $p_i$ is strictly positive, and the entire vector sums exactly to $1.0$.
34	
35	Here is the crucial reality: **given the exact same weights **$\theta$** and the exact same input sequence **$[x_1, \dots, x_t]$**, the forward pass computes identical floating-point logits and identical softmax probabilities every single time.** If you inspect the probability vector for the prompt `"The capital of France is"`, the model will assign the exact same probability (for instance, $0.98214$) to the token `" Paris"` on Monday morning, on Tuesday night, and ten years from now. The model does not change its mind, forget, or dream.
36	
37	Where, then, does randomness enter the system?
38	
39	<hepta-color type="text" color="yellow">The variation comes entirely from the </hepta-color><hepta-color type="text" color="yellow">**token selection algorithm**</hepta-color><hepta-color type="text" color="yellow"> running in the host execution loop outside the neural network. Once the model outputs the probability distribution </hepta-color>$\mathbf{p}$<hepta-color type="text" color="yellow">, the inference runtime must answer a simple engineering question: </hepta-color><hepta-color type="text" color="yellow">*which token ID should we actually pick to append to the context window?*</hepta-color> [\[01:07\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=67.16&playbackEnd=76.204&_agentLine=10-12)
40	
41	<hepta-color type="text" color="yellow">You can choose to select tokens deterministically, or you can choose to select them probabilistically. That architectural choice is the boundary between </hepta-color><hepta-color type="text" color="yellow">**greedy decoding**</hepta-color><hepta-color type="text" color="yellow"> and </hepta-color><hepta-color type="text" color="yellow">**stochastic sampling**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
42	
43	---
44	
45	## Greedy Decoding vs. Stochastic Sampling
46	
47	### Greedy Decoding
48	
49	The most intuitive strategy for picking the next token is to take the one with the highest assigned probability. This strategy is known as **greedy decoding** or an **argmax** decision rule:
50	
51	$$
52	x_{t+1} = \arg\max_{v \in V} P(v \mid x_1, \dots, x_t)
53	$$
54	
55	<hepta-color type="text" color="yellow">If token ID </hepta-color><hepta-color type="text" color="yellow">`4025`</hepta-color><hepta-color type="text" color="yellow"> has a probability of </hepta-color>$0.42$<hepta-color type="text" color="yellow"> and every other token in the vocabulary has a probability strictly less than </hepta-color>$0.42$<hepta-color type="text" color="yellow">, greedy decoding selects token </hepta-color><hepta-color type="text" color="yellow">`4025`</hepta-color><hepta-color type="text" color="yellow">. Because no random seed is consulted and no dice are rolled, greedy decoding is 100% deterministic.</hepta-color> If you run greedy decoding ten times on the same prompt, you receive the exact same completion ten times.
56	
57	However, <hepta-color type="text" color="yellow">machine learning researchers discovered early on that pure greedy decoding produces surprisingly poor text in long-form generation.</hepta-color>
58	
59	### Why Pure Maximization Fails in Practice
60	
61	If an LLM is trained to predict the most likely next word, why would always picking the most likely word cause text generation to degrade?
62	
63	Counter-intuitively, greedily selecting the token with the highest probability at every step leads to two distinct pathological behaviors:
64	
65	1. **Repetitive loops:** The model enters cycles where it repeats the same phrase or sentence over and over (e.g., \*"in addition to the fact that... in addition to the fact that..."\*). Because the choice at step $t$ conditions step $t+1$, picking a common high-probability transition can trap the context window in a self-reinforcing probability basin.
66	
67	2. **Dull, unnatural phrasing:** Human language does not consist of endless sequences of the single most probable word. In linguistics and information theory, this is analyzed through **surprisal** (the negative log-probability of a token, $-\log_2 P(x)$). When humans write or speak, our information density fluctuates: we mix common structural words with surprising, specific, or creative words. An essay written by picking exclusively the highest-probability token at every step reads like a generic, robotic summary that quickly collapses into bland circular patterns.
68	
69	<hepta-color type="text" color="yellow">Greedy decoding also suffers from a structural blind spot known as a </hepta-color><hepta-color type="text" color="yellow">*local optimum trap*</hepta-color><hepta-color type="text" color="yellow">. Because greedy selection only looks one token ahead, choosing the highest-probability token at step </hepta-color>$t$<hepta-color type="text" color="yellow"> might lock the model into a branch where all downstream tokens have minuscule probabilities. Conversely, choosing the second-highest token at step </hepta-color>$t$<hepta-color type="text" color="yellow"> might unlock a phrase that has vastly higher cumulative probability over the entire sequence. </hepta-color><hepta-color type="text" color="yellow">While </hepta-color><hepta-color type="text" color="yellow">**beam search**</hepta-color><hepta-color type="text" color="yellow"> (maintaining a set of top-scoring candidate paths) can mitigate this for translation or summarization, beam search also suffers from repetitive degeneration when applied to open-ended creative generation.</hepta-color>
70	
71	### Stochastic Sampling: The Categorical Lottery
72	
73	<hepta-color type="text" color="yellow">To break repetitive loops and produce fluent prose, systems engineers do not use greedy selection for open generation. Instead, they treat the softmax output vector </hepta-color>$\mathbf{p}$<hepta-color type="text" color="yellow"> as a </hepta-color><hepta-color type="text" color="yellow">**categorical distribution**</hepta-color><hepta-color type="text" color="yellow">—a multi-sided die where each face represents a token in the vocabulary, weighted by its assigned probability.</hepta-color>
74	
75	Imagine a simplified vocabulary containing only four tokens:
76	
77	| Token | Logit ($z$) | Probability ($p$) |
78	| --- | --- | --- |
79	| `" dog"` | $2.1$ | $0.55$ |
80	| `" cat"` | $1.4$ | $0.27$ |
81	| `" bird"` | $0.8$ | $0.15$ |
82	| `" car"` | $-1.2$ | $0.03$ |
83	
84	Under greedy decoding, `" dog"` is picked every single time ($100\%$ selection frequency) because $0.55$ is the maximum.
85	
86	<hepta-color type="text" color="yellow">Under </hepta-color><hepta-color type="text" color="yellow">**stochastic sampling**</hepta-color><hepta-color type="text" color="yellow">, the runtime samples from the distribution. We generate a uniform random floating-point number </hepta-color>$r \in [0, 1)$<hepta-color type="text" color="yellow"> and check where it lands along the cumulative probability intervals:</hepta-color>
87	
88	- <hepta-color type="text" color="yellow">If </hepta-color>$r \in [0.00, 0.55)$<hepta-color type="text" color="yellow">, pick </hepta-color><hepta-color type="text" color="yellow">`" dog"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
89	
90	- <hepta-color type="text" color="yellow">If </hepta-color>$r \in [0.55, 0.82)$<hepta-color type="text" color="yellow">, pick </hepta-color><hepta-color type="text" color="yellow">`" cat"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
91	
92	- <hepta-color type="text" color="yellow">If </hepta-color>$r \in [0.82, 0.97)$<hepta-color type="text" color="yellow">, pick </hepta-color><hepta-color type="text" color="yellow">`" bird"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
93	
94	- <hepta-color type="text" color="yellow">If </hepta-color>$r \in [0.97, 1.00)$<hepta-color type="text" color="yellow">, pick </hepta-color><hepta-color type="text" color="yellow">`" car"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
95	
96	<hepta-color type="text" color="yellow">Over many runs, </hepta-color><hepta-color type="text" color="yellow">`" dog"`</hepta-color><hepta-color type="text" color="yellow"> will be chosen roughly 55% of the time, </hepta-color><hepta-color type="text" color="yellow">`" cat"`</hepta-color><hepta-color type="text" color="yellow"> 27% of the time, and </hepta-color><hepta-color type="text" color="yellow">`" bird"`</hepta-color><hepta-color type="text" color="yellow"> 15% of the time. Even though the model gave </hepta-color><hepta-color type="text" color="yellow">`" dog"`</hepta-color><hepta-color type="text" color="yellow"> the highest score, </hepta-color><hepta-color type="text" color="yellow">`" cat"`</hepta-color><hepta-color type="text" color="yellow"> or </hepta-color><hepta-color type="text" color="yellow">`" bird"`</hepta-color><hepta-color type="text" color="yellow"> will occasionally win the draw.</hepta-color> 
97	
98	When you allow the sampler to select slightly less likely words along the way at random, the resulting generation immediately sounds more natural, dynamic, and human. But as soon as token $t+1$ differs, the context passed into step $t+2$ is entirely different. That single random choice permanently alters every future forward pass of the autoregressive loop, sending the continuation down a completely distinct branch of possibilities. [\[01:16\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=76.214&playbackEnd=83.61&_agentLine=11) [\[01:23\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=83.62&playbackEnd=92.322&_agentLine=12)
99	
100	---
101	
102	## The Temperature Parameter ($T$)
103	
104	When you call an LLM API in Python or TypeScript, you almost certainly specify a parameter named `temperature`.
105	
106	A common misconception among developers is that temperature changes how the model "thinks," modifies internal neural weights, or instructs the attention heads to explore broader memories. In reality, **temperature never touches the model parameters.** The neural network remains frozen.
107	
108	Temperature is simply a single scalar divisor applied to the raw logits inside the softmax equation before probabilities are calculated.
109	
110	### The Math of Logit Scaling
111	
112	Let $\mathbf{z} = [z_1, z_2, \dots, z_{|V|}]$ be the raw logit output emitted by the final layer of the network. The temperature-scaled softmax is defined as:
113	
114	$$
115	P(x_{t+1} = v_i) = \frac{e^{z_i / T}}{\sum_{j=1}^{|V|} e^{z_j / T}}
116	$$
117	
118	<hepta-color type="text" color="yellow">Where </hepta-color>$T > 0$<hepta-color type="text" color="yellow"> is the temperature parameter.</hepta-color>
119	
120	<hepta-color type="text" color="yellow">Let us trace what dividing by </hepta-color>$T$<hepta-color type="text" color="yellow"> does to the arithmetic before the exponential function </hepta-color>$e^{(\cdot)}$<hepta-color type="text" color="yellow"> is evaluated.</hepta-color>
121	
122	```
123	       [Raw Logits z]
124	              │
125	              ▼
126	   Divide by Temperature (z / T)
127	              │
128	              ▼
129	        [Exponentiate]
130	              │
131	              ▼
132	     [Normalize to Sum = 1]
133	              │
134	              ▼
135	  [Adjusted Probabilities P]
136	```
137	
138	### Case 1: Baseline ($T = 1.0$)
139	
140	When $T = 1.0$, $z_i / 1.0 = z_i$. <hepta-color type="text" color="yellow">The logits are unaltered</hepta-color>. Softmax computes the mathematical baseline distribution that the model was trained to output.
141	
142	### Case 2: Low Temperature ($T \to 0$, e.g., $T = 0.2$)
143	
144	When $T$ is small (a fraction between $0$ and $1$), dividing by $T$ is mathematically equivalent to multiplying by a large number. 
145	
146	<hepta-color type="text" color="yellow">Suppose two tokens have logits </hepta-color>$z_1 = 4.0$<hepta-color type="text" color="yellow"> and </hepta-color>$z_2 = 2.0$<hepta-color type="text" color="yellow">. The difference between them is </hepta-color>$\Delta = 2.0$<hepta-color type="text" color="yellow">.
147	If we set </hepta-color>$T = 0.2$<hepta-color type="text" color="yellow">:</hepta-color>
148	
149	- $z_1 / 0.2 = 20.0$
150	
151	- $z_2 / 0.2 = 10.0$
152	
153	<hepta-color type="text" color="yellow">The absolute difference between the scaled logits has exploded from </hepta-color>$2.0$<hepta-color type="text" color="yellow"> to </hepta-color>$10.0$<hepta-color type="text" color="yellow">.</hepta-color> 
154	
155	Because the exponential function $e^x$ grows exponentially, $e^{20} \approx 4.85 \times 10^8$, whereas $e^{10} \approx 2.20 \times 10^4$. The ratio between them is no longer $e^2 \approx 7.4$, but $e^{10} \approx 22,026$. 
156	
157	<hepta-color type="text" color="yellow">When normalized, the probability of token 1 approaches </hepta-color>$0.99995$<hepta-color type="text" color="yellow">, while token 2 is crushed to near zero.</hepta-color> 
158	
159	<hepta-color type="text" color="yellow">As </hepta-color>$T \to 0$<hepta-color type="text" color="yellow">, the highest logit dwarfs every other logit in the vocabulary. The distribution turns into an acute, razor-sharp spike over the top candidate. In the theoretical limit </hepta-color>$T \to 0$<hepta-color type="text" color="yellow">, stochastic sampling becomes identical to greedy argmax decoding.</hepta-color>
160	
161	<hepta-color type="text" color="yellow">**When to use low temperature:**</hepta-color><hepta-color type="text" color="yellow"> Tasks that require strict precision, factual consistency, and conformity to schemas—such as code generation, SQL synthesis, JSON data extraction, and deterministic classification.</hepta-color>
162	
163	### Case 3: High Temperature ($T > 1.0$, e.g., $T = 1.5$ or $2.0$)
164	
165	When $T$ is greater than $1.0$, dividing by $T$ shrinks the logits toward zero.
166	
167	<hepta-color type="text" color="yellow">Using the same logits </hepta-color>$z_1 = 4.0$<hepta-color type="text" color="yellow"> and </hepta-color>$z_2 = 2.0$<hepta-color type="text" color="yellow">, set </hepta-color>$T = 2.0$<hepta-color type="text" color="yellow">:</hepta-color>
168	
169	- $z_1 / 2.0 = 2.0$
170	
171	- $z_2 / 2.0 = 1.0$
172	
173	<hepta-color type="text" color="yellow">The difference between the scaled logits has been cut in half, from </hepta-color>$2.0$<hepta-color type="text" color="yellow"> to </hepta-color>$1.0$<hepta-color type="text" color="yellow">.</hepta-color>
174	
175	When exponentiated, $e^2 \approx 7.39$ and $e^1 \approx 2.72$. The gap between the probabilities is compressed. As $T \to \infty$, every $z_i / T \to 0$. Since $e^0 = 1$ for all terms, the distribution collapses into a completely uniform distribution:
176	
177	$$
178	P(v_i) \to \frac{1}{|V|}
179	$$
180	
181	Every token in the vocabulary—common words, obscure terms, punctuation marks, and typos—becomes equally likely to be selected.
182	
183	<hepta-color type="text" color="yellow">**When to use high temperature:**</hepta-color><hepta-color type="text" color="yellow"> Brainstorming, poetry, diverse creative writing, or generating candidate hypotheses where variety is prized and downstream verification filters will catch low-quality outputs. Setting temperature too high (</hepta-color>$T \ge 1.8$<hepta-color type="text" color="yellow">), however, leads immediately to grammatical collapse, incoherent babbling, and hallucinations.</hepta-color>
184	
185	---
186	
187	## Truncation Strategies: Top-k and Top-p (Nucleus) Sampling
188	
189	While temperature adjusts the sharpness of the probability curve, it suffers from a major mathematical limitation: **it never zeros out impossible or absurd tokens.**
190	
191	Even at $T = 0.7$, a completely nonsensical token with a raw logit of $-10.0$ retains an exponential value $e^{-10/0.7} = e^{-14.28} \approx 6.2 \times 10^{-7}$. That probability is tiny, but in a vocabulary of 100,000 tokens, the long tail of absurd or ungrammatical words collectively accumulates significant probability mass. In a generation run of 1,000 tokens, drawing from that tail becomes an inevitability.
192	
193	To prevent the sampler from ever selecting from the pathological long tail, practitioners use **truncation strategies**. These algorithms cut off low-probability candidates entirely before sampling occurs.
194	
195	```
196	Full Vocabulary Distribution (with long tail of gibberish)
197	                       │
198	       ┌───────────────┴───────────────┐
199	       ▼                               ▼
200	[Top-k Truncation]             [Top-p Truncation]
card "Why Answers Differ" [c361bae7-9b1e-45d1-a237-61b8c5a9f49c] 353 lines
201	Keep top k tokens;             Keep smallest set of tokens
202	zero out all ranks > k         whose cumulative sum >= p
203	       │                               │
204	       └───────────────┬───────────────┘
205	                       ▼
206	         Re-normalize remaining mass to 1.0
207	                       │
208	                       ▼
209	          Sample token via lottery
210	```
211	
212	### Top-k Sampling
213	
214	The simplest truncation strategy is **Top-k sampling**.
215	
216	1. <hepta-color type="text" color="yellow">Sort all tokens in descending order of probability: </hepta-color>$p_{(1)} \ge p_{(2)} \ge \dots \ge p_{(|V|)}$<hepta-color type="text" color="yellow">.</hepta-color>
217	
218	   1. <hepta-color type="text" color="yellow">Retain only the top </hepta-color>$k$<hepta-color type="text" color="yellow"> tokens (for example, </hepta-color>$k = 40$<hepta-color type="text" color="yellow"> or </hepta-color>$k = 50$<hepta-color type="text" color="yellow">).</hepta-color>
219	
220	2. Set the probability of all remaining tokens to zero: $p_{(i)} = 0$ for all $i > k$.
221	
222	3. Re-normalize the retained $k$ probabilities so they sum to $1.0$:
223	
224	   $$
225	   p_{(i)}' = \frac{p_{(i)}}{\sum_{j=1}^{k} p_{(j)}}
226	   $$
227	
228	4. Draw a token randomly from the truncated distribution $p'$.
229	
230	<hepta-color type="text" color="yellow">Top-k effectively eliminates catastrophic tail errors: the sampler can never draw a token outside the top </hepta-color>$k$<hepta-color type="text" color="yellow"> candidates.</hepta-color>
231	
232	<hepta-color type="text" color="yellow">However, Top-k has a rigid systems flaw: </hepta-color>$k$<hepta-color type="text" color="yellow">** is a static constant, but the model's confidence varies wildly from token to token.**</hepta-color>
233	
234	- Consider a high-confidence prompt: `"The capital of France is"`. Here, `" Paris"` might command $99\%$ probability, while the next 39 tokens are irrelevant noise. Forcing $k = 40$ artificially keeps 39 bad candidates in the lottery.
235	
236	- Consider an open-ended prompt: `"Once upon a"`. Here, dozens of words (`" time"`, `" day"`, `" cold"`, `" midnight"`, `" sunny"`) are all valid continuations. A small $k$ cuts off genuine, high-quality stylistic choices.
237	
238	### Top-p (Nucleus) Sampling
239	
240	To fix the rigidity of Top-k, researchers introduced **Top-p sampling**, also known as **nucleus sampling**.
241	
242	Instead of fixing the *number* of candidate tokens, Top-p fixes the *cumulative probability threshold* (e.g., $p = 0.90$ or $0.95$). It dynamically adapts the candidate pool size based on the model's internal confidence:
243	
244	1. Sort all tokens in descending order: $p_{(1)} \ge p_{(2)} \ge \dots \ge p_{(|V|)}$.
245	
246	2. Find the smallest index $M$ such that the cumulative probability mass exceeds threshold $p$:
247	
248	   $$
249	   \sum_{i=1}^{M} p_{(i)} \ge p
250	   $$
251	
252	3. Truncate the vocabulary at rank $M$, dropping all tokens from $M+1$ onward.
253	
254	4. Re-normalize the top $M$ tokens so their probabilities sum to $1.0$:
255	
256	   $$
257	   p_{(i)}' = \frac{p_{(i)}}{\sum_{j=1}^{M} p_{(j)}} \quad \text{for } i \le M
258	   $$
259	
260	5. Draw the next token from this dynamic "nucleus."
261	
262	Observe how elegantly Top-p responds to different context situations:
263	
264	| Context State | Distribution Shape | Size of Nucleus ($M$) with $p=0.90$ | Behavior |
265	| --- | --- | --- | --- |
266	| **High certainty** (e.g., `"The chemical formula for water is H2"`) | Spike: $P(\text{"O"}) = 0.98$ | **1 token** ($M=1$) | Acts like greedy argmax; avoids introducing randomness when there is only one correct answer. |
267	| **Low certainty** (e.g., `"The mysterious visitor entered through the"`) | Flat: dozens of viable nouns each with $1\text{--}3\%$ probability | **40 to 80 tokens** ($M \gg 1$) | Expands the pool dynamically, permitting creative and diverse phrasing. |
268	
269	<hepta-color type="text" color="yellow">In modern production systems, the standard recipe is to combine them: apply temperature scaling first, apply Top-p truncation next (often set around </hepta-color>$0.8\text{--}0.95$<hepta-color type="text" color="yellow">), and finally draw from the remaining nucleus.</hepta-color>
270	
271	---
272	
273	## Systems Reality: Why is `temperature=0` Still Sometimes Non-Deterministic?
274	
275	As a backend engineer, you might reason: *"If I set **`temperature=0`** (or invoke greedy decoding via **`top_p=1.0`**), the sampling lottery is completely disabled. Therefore, my API calls must be 100% bitwise deterministic."*
276	
277	Yet, <hepta-color type="text" color="yellow">in production environments hosting large models across GPU clusters, calling an LLM with </hepta-color><hepta-color type="text" color="yellow">`temperature=0`</hepta-color><hepta-color type="text" color="yellow"> can still occasionally yield different tokens.</hepta-color>
278	
279	Why does this happen? Is the model secretly randomized?
280	
281	The cause is not algorithmic; <hepta-color type="text" color="yellow">it is a hardware-level systems phenomenon rooted in </hepta-color><hepta-color type="text" color="yellow">**floating-point non-associativity**</hepta-color><hepta-color type="text" color="yellow"> and </hepta-color><hepta-color type="text" color="yellow">**parallel reduction schedules**</hepta-color><hepta-color type="text" color="yellow"> on GPUs.</hepta-color>
282	
283	### <hepta-color type="text" color="yellow">Floating-Point Addition Is Not Associative</hepta-color>
284	
285	<hepta-color type="text" color="yellow">In pure mathematics, addition is associative: </hepta-color>$(a + b) + c = a + (b + c)$<hepta-color type="text" color="yellow">.</hepta-color>
286	
287	<hepta-color type="text" color="yellow">In computer systems using IEEE 754 floating-point representations (especially reduced-precision formats like FP16 or BF16 used in deep learning), </hepta-color><hepta-color type="text" color="yellow">**floating-point addition is not associative**</hepta-color><hepta-color type="text" color="yellow">:</hepta-color>
288	
289	$$
290	(a + b) + c \neq a + (b + c)
291	$$
292	
293	<hepta-color type="text" color="yellow">Because floating-point numbers have limited bits of precision for the significand (mantissa), adding a very small number to a very large number results in rounding error. The exact value of the final sum depends strictly on the </hepta-color><hepta-color type="text" color="yellow">*order*</hepta-color><hepta-color type="text" color="yellow"> in which the intermediate additions take place.</hepta-color>
294	
295	### Parallel GPU Reductions
296	
297	Modern GPU acceleration libraries (such as NVIDIA cuBLAS or CUTLASS) execute massive matrix multiplications and attention reductions across thousands of streaming multiprocessors (SMs) concurrently. 
298	
299	To maximize throughput and hide memory latency, GPU kernels schedule thread blocks dynamically. Depending on subtle microarchitectural conditions—memory bus contention, clock frequency variations, cache line conflicts, or concurrent tenant workloads on the same physical chip—different thread blocks finish their partial dot products in slightly different orders.
300	
301	When atomic addition operations (`atomicAdd`) or parallel reduction trees sum these partial values, the summation order shifts dynamically between runs:
302	
303	```
304	Run 1 order:  (PartialSum_A + PartialSum_B) + PartialSum_C  ==>  Logit = 14.0000019
305	Run 2 order:  PartialSum_A + (PartialSum_B + PartialSum_C)  ==>  Logit = 13.9999990
306	```
307	
308	### The Tie-Breaking Boundary
309	
310	In 99.9% of generation steps, a drift of $10^{-6}$ in a logit does not matter: one candidate is ahead by a noticeable margin, so argmax selects it regardless.
311	
312	However, if two rival tokens have logits that are nearly identical (for example, $z_{\text{tokenA}} = 14.000000$ and $z_{\text{tokenB}} = 14.000001$), that tiny numerical perturbation in the last decimal place can flip which token wins the $\arg\max$ comparison.
313	
314	As soon as a single token flips from `tokenA` to `tokenB` at step 12:
315	
316	1. `tokenB` is appended to the context sequence.
317	
318	2. Step 13 receives an entirely different prompt vector.
319	
320	3. The butterfly effect propagates through all subsequent attention layers.
321	
322	4. The remaining generation diverges completely from that point forward.
323	
324	### What About the API `seed` Parameter?
325	
326	Major model providers offer a `seed` integer parameter in their APIs. When you supply a fixed seed, the backend fixes the pseudo-random number generator (PRNG) state used for stochastic sampling. 
327	
328	Setting a `seed` together with `temperature=0` makes outputs far more consistent, but provider documentation will always caution that **deterministic reproducibility is not guaranteed**. Changes in backend GPU architectures, driver upgrades, batch sizes in dynamic batching schedulers (like vLLM or TensorRT-LLM), and non-deterministic kernel implementations mean that true bitwise determinism across distributed production clusters remains an active systems challenge.
329	
330	---
331	
332	## Key Terms Reference
333	
334	| Key Term | Definition & Systems Role |
335	| --- | --- |
336	| **Greedy decoding** | Selecting the token with the highest probability ($\arg\max$) at each step. Fast and deterministic, but prone to repetitive loops and stiff text. |
337	| **Stochastic sampling** | Treating the output probability vector as a weighted categorical distribution and randomly drawing the next token. |
338	| **Temperature (**$T$**)** | A hyperparameter that scales raw logits prior to softmax ($z_i / T$). Flattens or sharpens the distribution without altering model weights. |
339	| **Logit scaling** | The division of unnormalized outputs by a scalar factor to modulate relative probability spreads across exponential terms. |
340	| **Top-k sampling** | A truncation strategy that retains only the $k$ highest-probability tokens and zeros out the remainder. |
341	| **Top-p (Nucleus) sampling** | A dynamic truncation strategy that retains the smallest subset of tokens whose cumulative probability reaches threshold $p$. |
342	| **Categorical distribution** | A discrete probability distribution describing the odds of picking one item out of $K$ distinct categories. |
343	| **Floating-point non-determinism** | Output variance arising from hardware parallel reduction order and non-associative FP16/BF16 arithmetic on GPUs. |
344	
345	---
346	
347	## From Output Samplers to Internal Parameters
348	
349	You now know that a language model is a deterministic probability calculator whose surface variability is controlled by external decoding hyperparameters like temperature, Top-k, and Top-p. When an API returns a different answer, the model is not changing its mind—the host loop is simply rolling a weighted die over the model's calculated distribution.
350	
351	Throughout this breakdown, we treated the model's internal parameters $\theta$ as a frozen, pre-existing asset. We assumed the model already knows that `" Paris"` belongs near `" capital of France"` and that nonsense words belong in the negative logit basement.
352	
353	In the next part, <hepta-color type="text" color="yellow">we step backward into the factory where those parameters are born. We will investigate </hepta-color><hepta-color type="text" color="yellow">**Pretraining at Scale**</hepta-color><hepta-color type="text" color="yellow">—examining how hundreds of billions of random dials are nudged into coherence by predicting the held-out last word across oceans of raw human text.</hepta-color>

## Note 5: Pretraining at Scale

- id: `3bdaf846-df06-4fea-a029-a8579ee9f827`
- created: 2026-11-24T14:13:45.868Z
- last_edited: 2026-11-25T07:44:14.471Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Pretraining at Scale" [3bdaf846-df06-4fea-a029-a8579ee9f827] 323 lines
--- Databases ---
none
1	# Pretraining at Scale
2	
3	> **Source:** [Large Language Models explained briefly](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=83.62&playbackEnd=92.322&_agentLine=12-28)
4	>
5	> This video segment explains how large language models acquire their predictive power by treating every piece of internet text as a training target, tuning hundreds of billions of random parameters through backpropagation across compute workloads that span hundreds of millions of human-scale operations.
6	
7	If you inspected the raw binary weights of a modern frontier model such as LLaMA 3 70B, you would find an array of 70 billion numbers. If you asked the engineers who built that model to tell you why parameter number 41,829,310 in layer 38 has the exact floating-point value `0.04183`, not a single human on Earth could tell you. No software developer wrote that number into a configuration file, and no linguist crafted a grammar rule to justify it.
8	
9	<hepta-color type="text" color="yellow">In earlier parts of this course, we treated the model as a pre-existing mathematical function:</hepta-color>
10	
11	$$
12	P(\text{next token} \mid \text{context}; \theta)
13	$$
14	
15	We examined how this function takes a prompt, computes a probability distribution over a vocabulary, and emits tokens via an autoregressive loop. We treated $\theta$—the parameters—as a static, frozen asset. 
16	
17	<hepta-color type="text" color="yellow">Now we must pull back the curtain on the engine room. Where does </hepta-color>$\theta$<hepta-color type="text" color="yellow"> actually come from? </hepta-color><hepta-color type="text" color="yellow">**How does an uninitialized block of computer memory containing pure random noise transform into an artifact capable of writing Python code, translating natural languages, and answering complex reasoning queries?**</hepta-color><hepta-color type="text" color="yellow"> The answer is </hepta-color><hepta-color type="text" color="yellow">**pretraining at scale**</hepta-color> [\[01:12\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=83.62&playbackEnd=92.322&_agentLine=12).
18	
19	---
20	
21	## Parameters as Continuous Learned Dials
22	
23	To a systems engineer, an LLM parameter is nothing more than a continuous floating-point number stored in high-bandwidth memory (VRAM). In production models, these numbers are stored as 16-bit floating-point values—typically **FP16** or **BF16** (Bfloat16), taking up 2 bytes per parameter, or occasionally 8-bit / 4-bit integers in quantized serving systems.
24	
25	<hepta-color type="text" color="yellow">When researchers say an LLM has "parameters" or "weights", you can picture a control panel covered in hundreds of billions of tiny continuous dials. Turning any single dial alters the output probabilities emitted by the final layer of the network</hepta-color> [\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=108.2&playbackEnd=116.291&_agentLine=15-17).
26	
27	```
28	Uninitialized Weights:                  Trained Weights (Post-Pretraining):
29	[ -0.0821,  0.4192, -0.0019, ... ]       [  0.0142, -0.1983,  0.8821, ... ]
30	                 │                                        ▲
31	                 │                                        │
32	                 ▼                                        │
33	    Outputs Pure Gibberish                       Drives Down Loss Over
34	    Uniform Random Distribution                  Trillions of Real Tokens
35	    Across Vocabulary (|V|)                               │
36	                 │                                        │
37	                 └─────────── Optimization Loop ──────────┘
38	                              (SGD / AdamW via
39	                               Backpropagation)
40	```
41	
42	<hepta-color type="text" color="yellow">At the very beginning of training, before the model has seen a single sentence, every dial is initialized using </hepta-color><hepta-color type="text" color="yellow">**parameter initialization**</hepta-color><hepta-color type="text" color="yellow"> schemes (such as Gaussian normal distributions or Xavier/He initialization with small variances). </hepta-color>
43	
44	<hepta-color type="text" color="yellow">Because the parameters start completely random, feeding the prompt </hepta-color><hepta-color type="text" color="yellow">`"The capital of France is"`</hepta-color><hepta-color type="text" color="yellow"> into an uninitialized model produces pure uniform gibberish. The model might assign an identical probability of </hepta-color>$\approx \frac{1}{|V|}$<hepta-color type="text" color="yellow"> to every token in the vocabulary—predicting </hepta-color><hepta-color type="text" color="yellow">`"banana"`</hepta-color><hepta-color type="text" color="yellow">, </hepta-color><hepta-color type="text" color="yellow">`";"`</hepta-color><hepta-color type="text" color="yellow">, or </hepta-color><hepta-color type="text" color="yellow">`"Paris"`</hepta-color><hepta-color type="text" color="yellow"> with equal indifference</hepta-color> [\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=135.2&playbackEnd=142.633&_agentLine=18).
45	
46	The size of this dial panel has exploded over modern AI history:
47	
48	| Model | Parameter Count ($\theta$) | Precision (Bytes/Param) | Raw VRAM Just to Hold Weights |
49	| --- | --- | --- | --- |
50	| **GPT-2 (Small)** | 117 Million | FP32 (4 bytes) | \~468 MB |
51	| **GPT-2 (XL)** | 1.5 Billion | FP16 (2 bytes) | \~3 GB |
52	| **GPT-3** | 175 Billion | FP16 (2 bytes) | \~350 GB |
53	| **LLaMA 3 8B** | 8 Billion | BF16 (2 bytes) | \~16 GB |
54	| **LLaMA 3 70B** | 70 Billion | BF16 (2 bytes) | \~140 GB |
55	| **LLaMA 3 405B** | 405 Billion | BF16 (2 bytes) | \~810 GB |
56	
57	Notice the systems implication immediately: a 70-billion-parameter model stored at BF16 requires 140 GB of VRAM simply to load the weights into memory before performing a single calculation. During pretraining, this footprint multiplies several times over because the hardware must also store optimizer states, activations, and gradient tensors.
58	
59	---
60	
61	## The Self-Supervised Objective: The Free Lunch of Machine Learning
62	
63	Traditional supervised machine learning suffers from an expensive bottleneck: **human annotation**. If you want to train a model to detect spam, human workers must read thousands of emails and manually label them as `spam` or `ham`. If you want to detect medical tumors, certified radiologists must draw bounding boxes on thousands of MRI scans.
64	
65	Next-token prediction circumvents this bottleneck completely. It is **self-supervised learning** (often historically called unsupervised learning because no separate labels are created) [\[01:12\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=83.62&playbackEnd=92.322&_agentLine=12). The label is already embedded directly inside the raw text.
66	
67	Every document ever written on the internet is an infinite stream of self-contained training examples.
68	
69	### The Sliding Window Slice
70	
71	Consider an arbitrary sentence taken from an online article:
72	
73	> `"The quick brown fox jumps over the lazy dog"`
74	
75	<hepta-color type="text" color="yellow">The training harness turns this single sentence into multiple training steps using a sliding context slice:</hepta-color>
76	
77	1. <hepta-color type="text" color="yellow">**Step 1:**</hepta-color><hepta-color type="text" color="yellow"> Pass input </hepta-color><hepta-color type="text" color="yellow">`"The"`</hepta-color><hepta-color type="text" color="yellow">. The target ground truth is </hepta-color><hepta-color type="text" color="yellow">`"quick"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
78	
79	2. <hepta-color type="text" color="yellow">**Step 2:**</hepta-color><hepta-color type="text" color="yellow"> Pass input </hepta-color><hepta-color type="text" color="yellow">`"The quick"`</hepta-color><hepta-color type="text" color="yellow">. The target ground truth is </hepta-color><hepta-color type="text" color="yellow">`"brown"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
80	
81	3. <hepta-color type="text" color="yellow">**Step 3:**</hepta-color><hepta-color type="text" color="yellow"> Pass input </hepta-color><hepta-color type="text" color="yellow">`"The quick brown"`</hepta-color><hepta-color type="text" color="yellow">. The target ground truth is </hepta-color><hepta-color type="text" color="yellow">`"fox"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
82	
83	4. <hepta-color type="text" color="yellow">...</hepta-color>
84	
85	5. <hepta-color type="text" color="yellow">**Final Step:**</hepta-color><hepta-color type="text" color="yellow"> Pass input </hepta-color><hepta-color type="text" color="yellow">`"The quick brown fox jumps over the lazy"`</hepta-color><hepta-color type="text" color="yellow">. The target ground truth to predict is </hepta-color><hepta-color type="text" color="yellow">`"dog"`</hepta-color> [\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=142.643&playbackEnd=150.64600000000002&_agentLine=19-21).
86	
87	In each case, you hide the final word from the model, let the model compute its probability distribution across its entire vocabulary based on the preceding context, and compare its predicted probability distribution against the single word that actually appeared next [\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=150.656&playbackEnd=158.11&_agentLine=20-21).
88	
89	```
90	Training Passage:  "The quick brown fox jumps over the lazy dog"
91	                    └─────────────────────────────────┘   ▲
92	                                     │                    │
93	                           Context fed to LLM      Held-out Ground
94	                                                   Truth Target
95	```
96	
97	---
98	
99	## Quantifying Error: The Cross-Entropy Loss
100	
101	To adjust the dials systematically, a computer system cannot rely on qualitative descriptions like "close enough" or "bad guess." It needs a single, continuous, scalar number that measures exactly how wrong the model was. That scalar is the **loss function** $\mathcal{L}$.
102	
103	For next-token prediction, we use **Cross-Entropy Loss**. 
104	
105	Suppose our vocabulary $|V|$ contains 50,000 tokens, and the held-out target token is $x_{\text{target}} = \text{"dog"}$. The model runs its forward pass and outputs a probability $P(x_{\text{target}} \mid \text{context})$ for the correct token.
106	
107	The cross-entropy loss for that prediction is defined as:
108	
109	$$
110	\mathcal{L} = -\log P(x_{\text{target}})
111	$$
112	
113	Let us observe how this scalar behaves under different model predictions:
114	
115	- **Scenario A (Catastrophic Prediction):** The uninitialized model predicts $P(\text{"dog"}) = 0.0001$.
116	
117	  $$
118	  \mathcal{L} = -\ln(0.0001) \approx 9.21
119	  $$
120	
121	  The loss is a large positive number. The model assigned almost zero confidence to the truth.
122	
123	- **Scenario B (Mediocre Prediction):** After some training, the model predicts $P(\text{"dog"}) = 0.10$.
124	
125	  $$
126	  \mathcal{L} = -\ln(0.10) \approx 2.30
127	  $$
128	
129	  The loss has dropped substantially, but significant penalty remains.
130	
131	- **Scenario C (Highly Confident Prediction):** A well-trained model predicts $P(\text{"dog"}) = 0.85$.
132	
133	  $$
134	  \mathcal{L} = -\ln(0.85) \approx 0.16
135	  $$
136	
137	  The loss approaches zero. If the model were 100% certain ($P = 1.0$), $-\ln(1.0) = 0$, meaning zero error.
138	
139	### Why the Logarithm ($\log$)? Why Not Just $1 - P$?
140	
141	You might wonder: if our goal is simply to have zero penalty when $P = 1.0$ and positive penalty when $P < 1.0$, why not use a simple linear error like $1 - P$, or squared error $(1 - P)^2$?
142	
143	There are three critical mathematical and systems reasons why machine learning relies on $-\log(P)$:
144	
145	1. **Extreme Penalty for Blind Confidence:** If you use $1 - P$, the maximum possible penalty when the model is completely wrong ($P \to 0$) is capped at $1.0$. But with $-\log(P)$, as $P \to 0$, the loss shoots up toward $+\infty$. This creates a massive gradient (steep slope) that forcefully punishes the network when it assigns near-zero probability to the true answer, driving rapid learning.
146	
147	2. **Turning Sequence Multiplication into Hardware-Friendly Addition:** To calculate the probability of generating an entire sequence of $N$ words, you multiply their probabilities together:
148	
149	   $$
150	   P(\text{sequence}) = P(w_1) \times P(w_2) \times \dots \times P(w_N)
151	   $$
152	
153	   Multiplying hundreds of small floating-point decimals causes computers to hit **floating-point underflow** (rounding to `0.00000000`). Because $\log(A \times B) = \log(A) + \log(B)$, taking the negative logarithm converts that fragile product into a stable sum:
154	
155	   $$
156	   \mathcal{L}_{\text{total}} = \sum_{t=1}^N -\log P(w_t)
157	   $$
158	
159	   This sum never underflows in VRAM and parallelizes cleanly on GPU hardware.
160	
161	3. **Mathematical Elegance with Softmax:** When you pair Cross-Entropy Loss with the Softmax activation function, the calculus simplifies beautifully. The derivative of $-\log(\text{softmax}(z)_i)$ with respect to logit $z_j$ is simply $(p_j - y_j)$—the model's predicted probability minus the true target. This prevents gradients from saturating and stalling during training (which we will derive in Topic 1.7).
162	
163	<hepta-color type="text" color="yellow">Minimizing cross-entropy loss is mathematically equivalent to maximizing the likelihood of the true training data. Every step of pretraining has one relentless objective: </hepta-color><hepta-color type="text" color="yellow">**force the model to reallocate its probability mass toward the token that actually appeared in the text**</hepta-color><hepta-color type="text" color="yellow"> </hepta-color><hepta-color type="text" color="yellow">[\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=158.12&playbackEnd=167.383&_agentLine=21-22)</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
164	
165	---
166	
167	## Backpropagation and Parameter Updates
168	
169	Once the scalar loss $\mathcal{L}$ is computed for a training example (or a batch of examples), how does the system know which of its 70 billion dials to turn, and in which direction?
170	
171	This is solved by an algorithm called **backpropagation** [\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=158.12&playbackEnd=167.383&_agentLine=21-22).
172	
173	While we will derive the exact calculus, chain rule, and matrix derivatives in Subtopics 1.5 through 1.12, the high-level intuition is straightforward:
174	
175	1. **Calculate the Gradient:** Backpropagation sweeps backward through the computation graph of the network, applying the chain rule of calculus to compute the **gradient** of the loss with respect to every single parameter $\theta$:
176	
177	   $$
178	   \nabla_\theta \mathcal{L} = \frac{\partial \mathcal{L}}{\partial \theta}
179	   $$
180	
181	   The gradient is a vector that tells you: *“If I increase parameter *$\theta_i$* by a tiny amount, will the loss go up or down, and how fast?”*
182	
183	2. **Nudge the Parameters (Gradient Descent):** Once the gradient vector is known, the optimizer updates the parameter vector in the opposite direction of the gradient:
184	
185	   $$
186	   \theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}
187	   $$
188	
189	   Here, $\eta$ (eta) is the **learning rate**—a very small hyperparameter (e.g., $10^{-4}$ or $10^{-5}$) that controls how far we move the dials in each iteration.
190	
191	```
192	       Forward Pass:
193	Tokens ─────────────► [ Layers & Weights θ ] ─────────────► Probabilities P(v)
194	                                                                 │
195	                                                                 ▼
196	                                                        Loss L = -log P(target)
197	                                                                 │
198	       Backward Pass:                                            ▼
199	Updated θ ◄────────── [ Optimizer Update ] ◄────────────── Gradients ∇_θ L
200	                         θ - η ∇_θ L                      (Backpropagation)
card "Pretraining at Scale" [3bdaf846-df06-4fea-a029-a8579ee9f827] 323 lines
201	```
202	
203	The physical consequence of this update is precise: it tweaks the internal weights so that the next time the network encounters this exact context (or one structurally similar to it), the probability assigned to the true target token increases slightly, while the probabilities of competing incorrect tokens decrease proportionally [\[01:48\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=158.12&playbackEnd=167.383&_agentLine=21-22).
204	
205	---
206	
207	## The Staggering Scale of Compute and Data
208	
209	Tuning billions of parameters by a tiny step requires unimaginable quantities of data and computation.
210	
211	### The Data Volume: Human Lifetimes of Text
212	
213	In the early days of modern language modeling, GPT-2 trained on roughly 40 gigabytes of internet text (WebText). By 2020, GPT-3 trained on approximately 300 billion tokens [\[01:12\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=92.332&playbackEnd=99.471&_agentLine=13-14). Today, models like LLaMA 3 train on over **15 trillion tokens**.
214	
215	To put this scale into perspective:
216	
217	- An average human reads at roughly 250 words per minute.
218	
219	- Reading 8 hours a day, an avid human reader consumes roughly 40 million words in an entire lifetime.
220	
221	- To read the raw text dataset fed into GPT-3, reading non-stop 24 hours a day, 7 days a week, with no sleep, would take **over 2,600 years** [\[01:12\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=92.332&playbackEnd=99.471&_agentLine=13-14).
222	
223	- For modern 15-trillion-token datasets, it would take more than **100,000 human lifetimes** of continuous reading.
224	
225	The model is exposed to a broader cross-section of recorded human text than any single human could ever perceive: technical documentation, encyclopedias, digitized books, scientific repositories, forum discussions, open-source code repositories, and mathematical proofs.
226	
227	### The Compute Volume: Floating-Point Operations (FLOPs)
228	
229	Training these models requires billions of matrix multiplications at every token step. The standard metric for measuring training compute is total **FLOPs** (Floating-Point Operations). Training a frontier model requires on the order of $10^{24}$ to $10^{25}$ FLOPs.
230	
231	Grant Sanderson (3Blue1Brown) offers a striking thought experiment to make $10^{25}$ operations graspable to human intuition:
232	
233	> Imagine you are a super-calculator capable of executing **one billion mathematical additions and multiplications every single second** ($10^9$ ops/sec). 
234	>
235	> How long would you have to sit there, computing non-stop at a billion operations a second, to execute the arithmetic required to train one frontier model?
236	>
237	> A year? 10,000 years?
238	>
239	> The real answer is **well over 100 million years** [\[02:25\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=189.42&playbackEnd=198.88&_agentLine=25-28).
240	
241	```
242	1 human reading 24/7 non-stop:
243	┌───────────────────────────┐
244	│ 2,600+ years to read      │  (GPT-3 dataset)
245	│ training text             │
246	└───────────────────────────┘
247	
248	1 processor performing 1,000,000,000 arithmetic operations / sec:
249	┌───────────────────────────┐
250	│ 100,000,000+ years        │  (Frontier model training compute)
251	│ to compute training FLOPs │
252	└───────────────────────────┘
253	```
254	
255	### The Infrastructure Reality
256	
257	Because no single computer can execute 100 million years of math in a reasonable timeframe, pretraining is inherently a distributed systems problem [\[02:55\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=251.109&playbackEnd=258.85&_agentLine=32-33).
258	
259	Training runs rely on supercomputing clusters consisting of tens of thousands of specialized accelerators (such as NVIDIA H100 or B200 GPUs). These GPUs are interconnected by extreme-bandwidth fabrics:
260	
261	- **NVLink** inside a single server chassis (offering 900 GB/s to 1.8 TB/s of bi-directional GPU-to-GPU bandwidth).
262	
263	- **InfiniBand** (e.g., 400 Gbps to 800 Gbps per NIC) across server racks.
264	
265	To divide the work across thousands of GPUs, engineers combine multiple distributed techniques:
266	
267	- **Data Parallelism (DP):** Distributing different batches of text across different workers.
268	
269	- **Tensor Parallelism (TP):** Splitting individual weight matrices across multiple GPUs because a single layer is too wide to fit in one GPU's memory.
270	
271	- **Pipeline Parallelism (PP):** Splitting different layers across sequential GPUs in a pipeline.
272	
273	When you call an LLM API in your daily work, you are querying the final weight snapshot produced by one of these multi-million-dollar distributed engineering runs.
274	
275	---
276	
277	## Generalization: The Emergence of World Models
278	
279	When a model repeats this loop across trillions of tokens, a profound phenomenon occurs.
280	
281	If the model merely memorized verbatim text snippets, it would be useless when presented with novel queries. But modern LLMs demonstrate strong **generalization**: when evaluated on text sequences they have never encountered before, their prediction loss drops, and they produce coherent, contextually accurate continuations [\[02:55\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=175.74&playbackEnd=183.448&_agentLine=23-24).
282	
283	```
284	                          Trillions of Diverse Training Examples
285	                           (Code, Math, Literature, Physics, Web)
286	                                             │
287	                                             ▼
288	                               [ Fixed Parameter Budget θ ]
289	                              (Must Compress All Data Patterns)
290	                                             │
291	                                             ▼
292	                       Model Develops Internal Representations:
293	                     - Grammatical Syntax
294	                     - Entity Relationships & Facts
295	                     - Algorithmic & Logical Execution Rules
296	                                             │
297	                                             ▼
298	                               Generalization to Unseen Text
299	```
300	
301	Why does an objective as simple as *"guess the next word"* force a network to learn logic, facts, and reasoning?
302	
303	Consider what is actually required to accurately predict the next word across diverse corpora:
304	
305	1. **Syntax and Grammar:** To predict that `"fox"` follows `"The quick brown"`, the network must encode parts of speech and sentence structure.
306	
307	2. **Factual Knowledge:** To predict that `"Paris"` follows `"The capital of France is"`, the network must allocate internal weights to encode associative facts about geography.
308	
309	3. **Code Execution:** To predict that `"8"` follows `def add(a, b): return a + b\nprint(add(3, 5)) -> "`, the network must internally simulate the execution rules of a programming runtime.
310	
311	4. **Theory of Mind and Narrative:** To predict how an antagonist reacts in a story, the model must track emotional states and character motivations.
312	
313	Because the model has a fixed capacity (e.g., 8 billion or 70 billion parameters) but must compress 15 trillion tokens of data, it cannot memorize every string verbatim. The only way to drive down cross-entropy loss across such a diverse dataset is to **compress the underlying generative rules of human language and thought** into its weight matrices. 
314	
315	The predictive capabilities of modern LLMs are not hard-coded features—they are **emergent side effects** of massive statistical compression [\[06:28\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=388.56&playbackEnd=397.352&_agentLine=49-50).
316	
317	---
318	
319	## From Internet Autocomplete to Useful Assistant
320	
321	Pretraining produces what researchers call a **base model** (or pretrained foundation model). A base model is an uncompromising internet text completer: given any prompt, it predicts what words are most likely to follow on the open web.
322	
323	However, as we will explore in the very next part, auto-completing raw internet text does not automatically make a system safe, truthful, or helpful [\[03:47\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=227.54&playbackEnd=236.2&_agentLine=29). If you prompt a base model with `"How do I break into a house?"`, an internet document might naturally continue with a step-by-step tutorial or a thriller novel scene. To turn this raw predictive engine into a responsive assistant that follows instructions and adheres to safety boundaries, models must undergo post-training alignment stages such as **Supervised Fine-Tuning (SFT)** and **Reinforcement Learning from Human Feedback (RLHF)** [\[03:47\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=236.88&playbackEnd=243.76&_agentLine=30-32).

## Note 6: Fluent but False → 模型的幻覺問題

- id: `76c20ee8-2c0a-488f-8f55-0a7cbef5006e`
- created: 2026-11-25T07:50:23.176Z
- last_edited: 2026-11-25T08:27:31.558Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Fluent but False → 模型的幻覺問題" [76c20ee8-2c0a-488f-8f55-0a7cbef5006e] 281 lines
--- Databases ---
none
1	# <hepta-color type="text" color="yellow">Fluent but False → 模型的幻覺問題</hepta-color>
2	
3	> **Source:** [Large Language Models explained briefly](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=227.54&playbackEnd=236.2&_agentLine=29-32) · [AI Research Learning Order](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=19#49ffb547-62a7-4f1e-b43c-afb3ef45f702)
4	>
5	> The source highlights the fundamental tension of generative language models: an architecture trained exclusively on next-token prediction across public internet data produces remarkably fluent text, but the goal of internet text continuation is fundamentally decoupled from the goal of being an honest, helpful assistant.
6	
7	Imagine you are interviewing a software engineer. During the technical discussion, they speak with calm authority, using perfect grammar, precise architectural terminology, and sophisticated sentence structures. Naturally, your brain makes an intuitive leap: someone who expresses themselves with such polish and syntactic clarity must understand the underlying system.
8	
9	Now imagine discovering that every third system call they described does not exist in the Linux kernel, the memory management flags they cited were invented on the spot, and their explanations were assembled purely by matching words that frequently appear together in technical forums.
10	
11	This mismatch is not a minor edge case. It is the defining operational paradox of modern artificial intelligence: a model can sound completely fluent without knowing whether any statement it generates is true. [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=19#49ffb547-62a7-4f1e-b43c-afb3ef45f702)
12	
13	To build reliable agents, design robust evaluation pipelines, and see through the marketing noise of AI benchmarks, you must look directly at this contradiction. <hepta-color type="text" color="yellow">Why does a model with hundreds of billions of parameters invent non-existent APIs with unwavering confidence?</hepta-color> <hepta-color type="text" color="yellow">To answer this, we have to inspect what the training objective actually rewards, how text autocomplete differs from assistance, and what happens inside the autoregressive loop when generation veers into the unknown.</hepta-color>
14	
15	---
16	
17	## The Decoupling of Fluency and Truth
18	
19	In human social interactions, fluency serves as a reliable proxy for competence. When someone struggles with basic grammar or constantly pauses to find common words, we infer hesitation or confusion. Conversely, when an author writes an elegant, grammatically pristine essay, we assume domain expertise. Over thousands of years of human communication, syntactic fluency and factual knowledge became tightly coupled in human psychology.
20	
21	<hepta-color type="text" color="yellow">In large language models, that correlation collapses entirely. Fluency and factual accuracy are driven by two separate dynamics:</hepta-color>
22	
23	- <hepta-color type="text" color="yellow">**Fluency**</hepta-color><hepta-color type="text" color="yellow"> is a structural property of local token transitions.</hepta-color> It requires mastering syntax, grammar, lexical collocations, agreement across clauses, and stylistic consistency. <hepta-color type="text" color="yellow">Because these structural patterns repeat trillions of times across every genre of text, modern transformer models learn them early and thoroughly.</hepta-color>
24	
25	- <hepta-color type="text" color="yellow">**Truth**</hepta-color><hepta-color type="text" color="yellow"> is a property of external reference.</hepta-color> A statement is true if its claim corresponds to empirical reality or valid logical inference in the physical world.
26	
27	A language model possesses no sensors, no access to an operating system runtime, and no connection to physical reality. It is a mathematical function executing linear algebra operations over continuous parameter matrices to output probability distributions over a discrete vocabulary. [\[LLM Brief 00:33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=33.38&playbackEnd=40.691&_agentLine=5-7)
28	
29	Because the parameters learn to predict words that sound natural in context, the model produces text that feels authoritative even when its factual grounding is nonexistent. The model does not first formulate a verified belief and then translate it into English; it generates high-probability English tokens, leaving human readers to project coherence and truth onto the sequence. [\[LLM Brief 06:45\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=405.07&playbackEnd=413.768&_agentLine=51-52)
30	
31	---
32	
33	## The Objective Mismatch: High Probability vs. Empirical Truth
34	
35	To understand why a model makes false claims, you must examine the loss function that shaped its weights. During the massive pretraining run we explored in Part 3, <hepta-color type="text" color="yellow">the model updates its parameters via backpropagation to minimize </hepta-color><hepta-color type="text" color="yellow">**cross-entropy loss**</hepta-color><hepta-color type="text" color="yellow"> on a held-out next token.</hepta-color> [\[LLM Brief 02:38\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=158.12&playbackEnd=167.383&_agentLine=21-22)
36	
37	<hepta-color type="text" color="yellow">Mathematically, given a context of previous tokens </hepta-color>$x_1, x_2, \dots, x_{t-1}$<hepta-color type="text" color="yellow">, the training harness passes the prefix through the network, obtains the predicted probability distribution </hepta-color>$P(\cdot \mid x_1, \dots, x_{t-1})$<hepta-color type="text" color="yellow">, and penalizes the network according to the negative log-likelihood of the actual next token </hepta-color>$x_t$<hepta-color type="text" color="yellow"> found in the dataset:</hepta-color>
38	
39	$$
40	\mathcal{L}_{\text{NLL}} = -\log P(x_t \mid x_1, \dots, x_{t-1})
41	$$
42	
43	<hepta-color type="text" color="yellow">When the model assigns a high probability to the token that actually appeared in the text, the loss approaches zero. When it assigns a low probability to that token, the loss spikes, driving parameter updates that nudge the weights in the opposite direction.</hepta-color>
44	
45	Now, consider the corpus on which this loss is computed: trillions of tokens harvested from the public web. [\[LLM Brief 01:23\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=83.62&playbackEnd=92.322&_agentLine=12-14) What is the internet?
46	
47	1. It contains peer-reviewed papers, encyclopedias, and verified technical documentation.
48	
49	2. It also contains science fiction, satire, corporate marketing hype, forum arguments, outdated tutorials, debunked medical myths, and superstitious folklore.
50	
51	The cross-entropy loss function treats every token in that corpus with equal mechanical impartiality. It does not contain an `is_factually_true` boolean flag. It asks only: *did this token follow those previous tokens in the scraped text?*
52	
53	### The Cost of Being Right
54	
55	<hepta-color type="text" color="yellow">Consider a concrete example of this </hepta-color><hepta-color type="text" color="yellow">**objective mismatch**</hepta-color><hepta-color type="text" color="yellow">: the widespread popular myth that "humans only use 10% of their brains."</hepta-color>
56	
57	<hepta-color type="text" color="yellow">Neurologists and medical scans confirm that humans use virtually all parts of their brain throughout the day. However, in popular culture, screenplays, self-help books, and clickbait articles across the web, the sentence beginning:</hepta-color>
58	
59	<hepta-color type="text" color="yellow">`"Contrary to popular belief, it is often said that humans only use..."`</hepta-color>
60	
61	<hepta-color type="text" color="yellow">is overwhelmingly followed by the token </hepta-color><hepta-color type="text" color="yellow">`"10%"`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
62	
63	<hepta-color type="text" color="yellow">If the language model encounters this sentence during pretraining and predicts </hepta-color><hepta-color type="text" color="yellow">`"10%"`</hepta-color><hepta-color type="text" color="yellow">, its loss is low. The optimization algorithm rewards it for capturing the statistical regularities of internet prose. If the model had somehow reasoned from neurobiology papers and assigned its highest probability mass to </hepta-color><hepta-color type="text" color="yellow">`"nearly 100%"`</hepta-color><hepta-color type="text" color="yellow">, the training harness would penalize it, because </hepta-color><hepta-color type="text" color="yellow">`"nearly 100%"`</hepta-color><hepta-color type="text" color="yellow"> did not match the string in that specific blog post.</hepta-color>
64	
65	Pretraining optimizes for **statistical likelihood within an internet distribution**, not empirical truth in the physical universe. When falsehoods, myths, or rhetorical exaggerations are common in human writing, predicting those falsehoods is what the loss function demands. [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0a9c1bb7-c814-4f73-8307-d5535350fe33?_agentLine=29#0e92e98a-e844-4290-b503-31bf6c7f041e)
66	
67	---
68	
69	## The Assistant Problem: Autocompleting Text vs. Helping a User
70	
71	A base pretrained model is an engine designed to continue a text stream. But a text continuer is not an assistant. [\[LLM Brief 03:47\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=227.54&playbackEnd=236.2&_agentLine=29)
72	
73	When software engineers interact with modern models via chat interfaces, they take the "assistant persona" for granted. We expect the model to listen, answer questions concisely, clarify ambiguities, admit limitations, and decline impossible requests.
74	
75	A raw **base model**—the weights directly resulting from pretraining before any instruction alignment—knows nothing of this persona. It simply calculates the conditional distribution $P(x_t \mid x_{<t})$ for whichever text sequence it receives. This leads to dramatic behavioral divergences between what a user wants and what an autocomplete engine provides.
76	
77	### Example 1: Fictional Inquiries
78	
79	Consider submitting the following prompt to a raw base model:
80	
81	```text
82	What is the capital of Atlantis?
83	```
84	
85	- **What an assistant should say:**
86	  *"Atlantis is a legendary, mythical island first described by the Greek philosopher Plato. Because it is not a real geographical location, it has no real-world capital city."*
87	
88	- **What a raw base model generates:**
89	  *"...is the royal citadel of Poseidonia, encircled by concentric rings of bronze and orichalcum walls, where the ten kings gathered every five years to offer sacrifices."*
90	
91	Why does the base model write this? Because across the corpus of classical mythology, fantasy literature, and speculative fiction, questions about Atlantis are not followed by pedagogical disclaimers; they are followed by descriptions of Poseidon's mythical citadel. In that genre, vivid fictional descriptions have the highest token probability. The base model has satisfied its objective perfectly: it autocompleted the document in the most statistically plausible style.
92	
93	### Example 2: Code Generation Under Ambiguity
94	
95	Suppose you pass this prompt to a raw base model:
96	
97	```text
98	Write a Python script to connect to my PostgreSQL database and query the users table.
99	```
100	
101	An engineer expects clean, modern Python code using `asyncpg` or `psycopg3`, with proper connection pooling and environment-variable credential handling.
102	
103	A base model, however, might autocomplete the prompt with:
104	
105	```text
106	I am getting an error: "psycopg2.OperationalError: could not connect to server: Connection refused". 
107	Did you verify that postgresql.service is active on systemctl? Here is my pg_hba.conf file:
108	```
109	
110	From the perspective of internet text statistics, your prompt looks identical to the opening post of a StackOverflow thread from 2012. On StackOverflow, a code request or question is frequently followed by a user reply describing an error or asking for configuration files. The model did not fail to process your words; it successfully predicted the continuation of a technical support thread.
111	
112	```
113	Expected Assistant Role:
114	User Prompt ───────────────────────────► Helpful, Factually Grounded Answer
115	
116	Raw Base Model Reality:
117	User Prompt ───────────────────────────► Most Likely Next Words in Web Text
118	                                          ├── StackOverflow flame war
119	                                          ├── Fantasy world-building
120	                                          └── Outdated tutorial snippet
121	```
122	
123	---
124	
125	## The Mechanics of Confident Hallucinations
126	
127	<hepta-color type="text" color="yellow">In AI engineering, when a model produces syntactically fluent statements that contradict reality, we call the failure a </hepta-color><hepta-color type="text" color="yellow">**factual hallucination**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color> But why do these errors sound so brazenly confident? Why does a model rarely say, *"I am unsure, and this function name might not exist"*?
128	
129	<hepta-color type="text" color="yellow">The answer lies in two interlocking systems: the voice of the training data and the autoregressive feedback loop.</hepta-color>
130	
131	### 1. The Authorial Bias of the Internet
132	
133	On the public internet, people rarely write with calibrated epistemic modesty. Bloggers, tutorial authors, technical writers, and forum contributors write with declarative certainty. 
134	
135	Articles do not begin with: *"I am an entity predicting words and I estimate a 42% probability that this shell command will work."* They say: *"Run **`systemctl restart nginx`** to apply your configuration."*
136	
137	<hepta-color type="text" color="yellow">Because declarative, assertive prose dominates the training distribution, authoritative phrasing carries high probability mass across almost all contexts. The model learns the surface markers of certainty—authoritative syntax, formal transitions, assertive verbs—long before it encounters any specific niche fact.</hepta-color> When it lacks clear evidence for a specific entity, it maintains the authoritative tone that its weights have established as universally probable.
138	
139	### 2. Autoregressive Error Propagation
140	
141	To see how a hallucination solidifies into an elaborate falsehood, trace the step-by-step state of the inference loop.
142	
143	Suppose a developer prompts a model:
144	
145	```text
146	How do I parse a JWT token using the Rust crate `auth-fast`?
147	```
148	
149	In reality, suppose `auth-fast` does not exist, or exists but has no JWT functionality.
150	
151	```
152	Step 1: The model receives the prompt into its context window.
153	        Context: ["How", "do", "I", "parse", ..., "`auth-fast`?"]
154	
155	Step 2: The model computes logits over its 100,000-token vocabulary.
156	        Because `auth-fast` is unfamiliar or rare, the probability distribution
157	        flattens over common Rust library idioms.
158	        Top candidates:
159	          - "Use" (0.18)
160	          - "The" (0.14)
161	          - "You" (0.11)
162	
163	Step 3: Sampling selects "You". The loop continues.
164	        A few steps later, the model generates:
165	        "You can call `auth_fast::verify_jwt()`"
166	```
167	
168	Here is the critical turning point: the moment the model samples the token sequence `` `auth_fast::verify_jwt()` ``, that fictitious identifier is not isolated in a sandbox. It is immediately appended to the model's own context buffer (the key-value cache of previous tokens).
169	
170	In the next iteration of the autoregressive loop, the model computes:
171	
172	$$
173	P(x_{t+1} \mid \text{Prompt} + \text{You can call auth\_fast::verify\_jwt()})
174	$$
175	
176	Now, the model conditions on its *own invented token*. What tokens naturally follow the introduction of a function in a software tutorial?
177	
178	- A code block demonstrating the arguments (`&token, &secret_key`).
179	
180	- An explanation of the return type (`Result<Claims, AuthError>`).
181	
182	- Example error-handling code using `match` or `?`.
183	
184	The model is no longer deciding whether the library exists. It is answering a new statistical question: *given a text that already mentions **`auth_fast::verify_jwt()`**, how does a technical tutorial typically proceed?*
185	
186	The autoregressive loop acts as an amplifier. Once an initial factual error is sampled into the context, every subsequent token is calculated to make that error look coherent, natural, and justified. The model generates comprehensive, beautifully formatted documentation for an API that has never been written.
187	
188	---
189	
190	## Aligning the Continuer: A First Look at Post-Training
191	
192	If pretraining produces a statistical engine that cares only about probability and nothing about honesty, how did we arrive at tools like Claude, ChatGPT, or specialized coding assistants?
193	
194	To convert a raw text continuer into an interactive assistant, AI researchers introduced a distinct second phase called **post-training alignment**. [\[LLM Brief 03:56\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=236.88&playbackEnd=243.76&_agentLine=30)
195	
196	```
197	┌────────────────────────────────┐
198	│      1. Pretraining            │  Objective: Next-token cross-entropy on internet text
199	│   (Hundreds of billions        │  Result: Unconstrained text continuer;
200	│    of parameters tuned)        │          fluent, uncensored, prone to hallucination
card "Fluent but False → 模型的幻覺問題" [76c20ee8-2c0a-488f-8f55-0a7cbef5006e] 281 lines
201	└───────────────┬────────────────┘
202	                │
203	                ▼
204	┌────────────────────────────────┐
205	│   2. Supervised Fine-Tuning    │  Objective: Cross-entropy on curated (Instruction, Response) pairs
206	│            (SFT)               │  Result: Model adopts the assistant persona and formatting
207	└───────────────┬────────────────┘
208	                │
209	                ▼
210	┌────────────────────────────────┐
211	│     3. Preference Tuning       │  Objective: Maximize reward / preference margin
212	│        (RLHF / DPO)            │  Result: Penalizes confident lies; rewards helpfulness,
213	└────────────────────────────────┘          safety, and calibrated admissions of ignorance
214	```
215	
216	<hepta-color type="text" color="yellow">This alignment pipeline typically combines two stages:</hepta-color>
217	
218	1. <hepta-color type="text" color="yellow">**Supervised Fine-Tuning (SFT):**</hepta-color>
219	   <hepta-color type="text" color="yellow">The base model is trained on tens of thousands of high-quality, curated dialogues structured as </hepta-color><hepta-color type="text" color="yellow">`User: <prompt>`</hepta-color><hepta-color type="text" color="yellow"> followed by </hepta-color><hepta-color type="text" color="yellow">`Assistant: <response>`</hepta-color><hepta-color type="text" color="yellow">.</hepta-color> <hepta-color type="text" color="yellow">Instead of autocompleting random web pages, the model is trained exclusively on demonstrations of ideal assistant behavior.</hepta-color> Here, it learns how an assistant speaks: answering directly, declining to invent facts, and formatting output cleanly.
220	
221	2. <hepta-color type="text" color="yellow">**Reinforcement Learning from Human Feedback (RLHF)**</hepta-color>** and **<hepta-color type="text" color="yellow">**Preference Optimization:**</hepta-color>
222	   Because demonstrations cannot cover every edge case, the model undergoes preference tuning. Human annotators (or <hepta-color type="text" color="yellow">automated critic models</hepta-color>) are presented with multiple candidate responses to the same prompt. They rank the responses based on criteria such as helpfulness, honesty, and harmlessness. [\[LLM Brief 04:04\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=244.48&playbackEnd=251.109&_agentLine=31-32)
223	
224	   - A response that invents a fictitious library function is assigned a steep penalty.
225	
226	   - <hepta-color type="text" color="yellow">A response that says </hepta-color><hepta-color type="text" color="yellow">*"The crate *</hepta-color><hepta-color type="text" color="yellow">*`auth-fast`*</hepta-color><hepta-color type="text" color="yellow">* does not appear to support JWT parsing; you should consider using *</hepta-color><hepta-color type="text" color="yellow">*`jsonwebtoken`*</hepta-color><hepta-color type="text" color="yellow">* instead"*</hepta-color><hepta-color type="text" color="yellow"> is given a high reward score.</hepta-color>
227	
228	   These reward signals are converted into parameter updates that steer the model toward outputs humans prefer. [\[LLM Brief 04:11\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0f77293f-0325-4d5d-8727-b82ba666145e?playbackStart=251.109&playbackEnd=258.85&_agentLine=32) (We will examine the full mathematical machinery of RLHF, reward models, and DPO when we reach Topic 7).
229	
230	### The Critical Systems Takeaway: Steering vs. Overwriting
231	
232	For an engineer building systems on top of LLMs, you must understand a vital distinction: **alignment does not rewrite the fundamental statistical nature of the model.**
233	
234	<hepta-color type="text" color="yellow">Post-training alignment adjusts the probability distribution at the surface; it steers the model's choices toward helpful completions and suppresses toxic or hallucinatory paths. But underneath the alignment layer lies the exact same pre-trained next-token prediction engine. The parameters that encode internet myths, conflicting viewpoints, and fictional narratives are still present in the network weights.</hepta-color>
235	
236	<hepta-color type="text" color="yellow">This explains why:</hepta-color>
237	
238	- <hepta-color type="text" color="yellow">**Jailbreaks work:**</hepta-color><hepta-color type="text" color="yellow"> Carefully crafted adversarial prompts can bypass alignment guidelines by framing a query as a creative screenplay or hypothetical fiction, allowing the raw text-completion engine to re-emerge.</hepta-color>
239	
240	- <hepta-color type="text" color="yellow">**Subtle hallucinations persist:**</hepta-color><hepta-color type="text" color="yellow"> When an aligned model enters unfamiliar territory with low data density, the pretraining autocompletion instinct reasserts itself, producing confident falsehoods wrapped in polite assistant phrasing.</hepta-color>
241	
242	- <hepta-color type="text" color="yellow">**RAG is necessary:**</hepta-color><hepta-color type="text" color="yellow"> Retrieval-Augmented Generation (RAG) exists precisely because you cannot trust the internal parameters of a language model to serve as a reliable relational database. By fetching verified factual chunks into the context window at inference time, you relieve the model of having to "remember" facts through weights, converting a high-risk memory task into a low-risk reading-comprehension task.</hepta-color>
243	
244	> <hepta-color type="text" color="yellow">以模型層面來說，幻覺問題沒有被完全解決掉，後續還要得靠 harness 近一步的去限縮這些問題，但依然沒辦法完整解決</hepta-color>
245	
246	---
247	
248	## Evaluating Claims in AI News and Research
249	
250	Understanding that high next-token probability is decoupled from truth provides an immediate filter for evaluating AI claims and research papers:
251	
252	| Surface Observation | Naive Assumption | Systems & Research Reality |
253	| --- | --- | --- |
254	| **Flawless, articulate prose** | The model "understands" the domain deeply. | The model has optimized local syntactic transitions across billions of similar training sentences. |
255	| **Authoritative citation generation** | The model verified the reference in a database. | The model matched the stylistic template of an academic bibliography and sampled plausible author surnames. |
256	| **Failure to admit ignorance** | The model is intentionally misleading or poorly coded. | The pretraining corpus rarely contains expressions of epistemic uncertainty; confident assertions have higher likelihood. |
257	| **Model claims a capability in a chat** | The model knows its own internal runtime capabilities. | The model has no introspection into its execution environment; it is predicting what an assistant typically claims to do. |
258	
259	When you read a paper claiming a model achieves "human-level reasoning" based on generated essays, you now know what question to ask first: *Did the evaluation measure genuine factual verification against an external ground truth, or did it merely measure fluency and surface similarity to human-written text?*
260	
261	---
262	
263	## Core Concepts Introduced
264	
265	To navigate the research papers ahead, make sure these foundational concepts are clear:
266	
267	- **Objective Mismatch:** The fundamental gap between what the pretraining loss function optimizes (minimizing negative log-likelihood of tokens in public internet text) and what human users require (factually accurate, helpful, and safe assistance).
268	
269	- **Factual Hallucination:** The generation of syntactically fluent, grammatically correct text that states unverifiable or demonstrably false claims as fact.
270	
271	- **Base Model:** A neural language model trained exclusively on the unsupervised next-token prediction objective over raw text, without instruction fine-tuning or human preference alignment.
272	
273	- **Supervised Fine-Tuning (SFT):** The process of training a base model on curated prompt-response pairs to teach it the conversational format and behavioral expectations of an assistant.
274	
275	- **RLHF (Reinforcement Learning from Human Feedback):** A post-training alignment method that optimizes model outputs against a reward model trained on human preference comparisons, penalizing unhelpful or deceptive completions.
276	
277	---
278	
279	## From Text Statistics to Internal Machinery
280	
281	We have established what a modern language model is predicting: it is a next-token probability function, trained via cross-entropy loss over trillions of tokens, whose output fluency is mathematically decoupled from factual truth. This completes our conceptual foundation for what an LLM does from the outside. With Lesson 1's bird's-eye view established, our next step is to open the computational black box and examine the actual physical structures that execute these predictions—starting with the neurons, layers, and weights of a foundational neural network.

## Note 7: Lesson 1 note

- id: `f563fc97-98db-4175-a199-fa046ed628a9`
- created: 2026-11-25T07:54:31.295Z
- last_edited: 2026-11-25T07:54:31.295Z
- whiteboards: AI Researcher
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Lesson 1 note" [f563fc97-98db-4175-a199-fa046ed628a9] 199 lines
--- Databases ---
none
1	# Lesson 1 note
2	
3	This lesson introduces the overarching roadmap of modern LLM research and establishes the foundational mental model of a language model: a deterministic next-token probability function whose apparent dialogue, variability, and emergent reasoning stem from autoregressive sampling, web-scale cross-entropy pretraining, and the decoupling of grammatical fluency from empirical truth.
4	
5	### [Course Roadmap](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/879713f7-2ff2-41a6-be63-c1acab3d77fd)
6	
7	- The entire curriculum is organized around a single foundational question: *what is an LLM actually predicting?*
8	
9	  - An LLM models $P(\text{next token} \mid \text{preceding tokens})$; every emergent capability and failure mode traces directly back to this mathematical objective.
10	
11	- The 10-topic progression reflects a historical chain of removed architectural bottlenecks:
12	
13	  - Sequence-to-sequence fixed vectors gave way to soft attention (Bahdanau), which gave way to fully parallel self-attention (Transformer), followed by autoregressive versus bidirectional objectives (GPT vs. BERT), retrieval grounding (RAG), post-training alignment (SFT, RLHF, DPO), tool-calling agent loops (ReAct, Toolformer), and hardware infrastructure constraints.
14	
15	- Pedagogical approach emphasizes engineering mechanisms over analogies:
16	
17	  - Concepts are grounded in array shapes, tensor transformations, memory layouts, and hardware latency profiles rather than superficial anthropomorphic metaphors.
18	
19	### [Next-Token Probability Function → LLM is basically the next token predict machine](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/f0c4c07f-65c2-44ce-9e43-dd4bae275df9)
20	
21	- A conversational model is fundamentally a script-continuation machine executing a next-token prediction function in an append-only loop.
22	
23	  - The model does not maintain an internal state of intent or a database of facts; it evaluates a context prefix and calculates the probability of what single word comes next.
24	
25	- Mathematical formalization of the model forward pass:
26	
27	  - Maps an input sequence of token IDs $(x_1, \dots, x_t)$ to an unnormalized real-valued logit vector $\mathbf{z} \in \mathbb{R}^{|V|}$, where $|V|$ is the fixed vocabulary size.
28	
29	  - Passes logits through the softmax activation function ($e^{z_i} / \sum e^{z_j}$) to produce a normalized probability distribution that strictly sums to $1.0$.
30	
31	  - The model never selects a single definitive truth; it assigns relative likelihood weights across its entire vocabulary.
32	
33	- The autoregressive generation loop and termination:
34	
35	  - The host inference engine executes an iterative event loop: run forward pass, sample token $x_{t+1}$, append it to the context buffer, and repeat.
36	
37	  - Loop termination relies on a designated control token (EOS, such as `<|endoftext|>`); when the model assigns near-$1.0$ probability to EOS, the runtime breaks the loop.
38	
39	- Systems implications for backend architecture:
40	
41	  - Generating text sequentially requires streaming via Server-Sent Events (SSE) to deliver interactive Time to First Token (TTFT) and hide Inter-Token Latency (ITL).
42	
43	  - Context growth imposes memory-bandwidth pressure; Key-Value (KV) caching saves past activation states in VRAM to prevent quadratic recomputation, but memory footprint scales linearly with generated tokens.
44	
45	  - Chat templates (e.g., ChatML) format multi-turn dialogue into a structured script syntax, setting the stage so that the highest-probability continuation is an assistant response.
46	
47	### [Why Answers Differ](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/c361bae7-9b1e-45d1-a237-61b8c5a9f49c)
48	
49	- The neural network itself is completely deterministic:
50	
51	  - Given identical weights $\theta$ and context tokens, the forward pass outputs the exact same logits and softmax probabilities every time; variability is injected entirely by the host decoding algorithm.
52	
53	- Failure modes of greedy decoding ($\arg\max$):
54	
55	  - Purely picking the top token at every step leads to repetitive degenerate loops and bland, robotic text because natural human writing fluctuates in surprisal ($-\log_2 P(x)$).
56	
57	  - Suffers from local optimum traps: a greedy choice at step $t$ may lock the model into a low-probability sequence, whereas a slightly less probable choice could unlock a sequence with higher cumulative probability.
58	
59	- Stochastic sampling treats the softmax output as a categorical distribution:
60	
61	  - Generates a random float to sample tokens proportionally to their probabilities, introducing natural variety; once a single token diverges, all subsequent context diverges.
62	
63	- The temperature parameter ($T$) acts as a logit divisor before softmax ($z_i / T$):
64	
65	  - Never touches model weights; it only scales the distribution.
66	
67	  - Low temperature ($T < 1.0$) amplifies differences, sharpening the distribution into a spike over top candidates (ideal for code, SQL, structured extraction).
68	
69	  - High temperature ($T > 1.0$) compresses differences toward a uniform distribution, increasing diversity but risking incoherent babble at $T \ge 1.8$.
70	
71	- Truncation strategies eliminate pathological long tails:
72	
73	  - Top-$k$ retains a fixed number of highest-probability tokens; rigid because model confidence varies wildly across contexts.
74	
75	  - Top-$p$ (nucleus) dynamically keeps the smallest candidate subset whose cumulative probability reaches threshold $p$, naturally contracting during high certainty and expanding during open-ended contexts.
76	
77	- Systems reality of non-determinism under `temperature=0`:
78	
79	  - Caused by GPU floating-point non-associativity ($(a+b)+c \neq a+(b+c)$) in reduced-precision arithmetic (FP16/BF16).
80	
81	  - Microarchitectural variations in concurrent GPU thread block reductions dynamically alter summation order, occasionally flipping close logit ties and causing autoregressive butterfly divergence.
82	
83	### [Pretraining at Scale](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/3bdaf846-df06-4fea-a029-a8579ee9f827)
84	
85	- Model parameters ($\theta$) start as continuous dials initialized with random Gaussian noise, outputting pure uniform gibberish prior to training.
86	
87	- The self-supervised next-token objective:
88	
89	  - Bypasses expensive human labeling by using raw internet text as its own label via sliding window slices (hide the last word, predict it, compare to ground truth).
90	
91	- Cross-entropy loss ($\mathcal{L} = -\log P(x_{\text{target}})$):
92	
93	  - Measures prediction error; minimizing loss is mathematically equivalent to maximizing the likelihood of the training data.
94	
95	  - The negative logarithm heavily penalizes overconfident incorrect predictions ($P \to 0 \implies \mathcal{L} \to +\infty$).
96	
97	  - Prevents floating-point underflow by converting fragile sequence probability multiplications into stable additions ($\sum -\log P$).
98	
99	  - Paired with softmax, its derivative simplifies cleanly to predicted probability minus ground truth ($p_j - y_j$), avoiding gradient saturation.
100	
101	- Parameter updates via backpropagation and gradient descent:
102	
103	  - Calculates the gradient vector $\nabla_\theta \mathcal{L}$ via the chain rule to determine the direction that reduces error, then nudges weights by learning rate $\eta$.
104	
105	- Scale of data and compute:
106	
107	  - Modern datasets exceed 15 trillion tokens (over 100,000 human lifetimes of continuous reading); training requires $>10^{24}$ FLOPs (equivalent to >100 million years of human-scale arithmetic).
108	
109	  - Demands distributed infrastructure across thousands of GPUs using Data, Tensor, and Pipeline Parallelism over high-speed interconnects (NVLink, InfiniBand).
110	
111	- Generalization through compression:
112	
113	  - Because billions of parameters cannot memorize trillions of tokens verbatim, driving down loss forces the model to compress the underlying generative rules of syntax, facts, and code execution into emergent internal representations.
114	
115	### [Fluent but False](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/76c20ee8-2c0a-488f-8f55-0a7cbef5006e)
116	
117	- Decoupling of fluency and empirical truth:
118	
119	  - Fluency is a local structural property of token syntax mastered early across trillions of training instances; truth requires external empirical correspondence to reality, which the model lacks.
120	
121	- The objective mismatch of pretraining:
122	
123	  - Cross-entropy loss rewards statistical likelihood within internet text distributions, not factual verification. If an internet myth or narrative exaggeration is statistically common, predicting the falsehood yields lower loss than predicting obscure reality.
124	
125	- Base models versus conversational assistants:
126	
127	  - A raw base model completes text without conversational alignment; prompting it with a question can trigger fictional dialogue or forum debates rather than a helpful direct answer.
128	
129	- Mechanics of confident hallucinations:
130	
131	  - Authorial bias: training data predominantly features authoritative, declarative prose rather than epistemic modesty, causing models to default to confident phrasing.
132	
133	  - Autoregressive amplification: once an invented token is sampled into the context buffer, subsequent iterations condition on that error as ground truth, generating coherent justifications for fictitious claims.
134	
135	- Post-training alignment (SFT and RLHF/DPO):
136	
137	  - Supervised Fine-Tuning demonstrates the assistant persona; preference optimization penalizes deceptive or unhelpful answers.
138	
139	  - Alignment steers surface probability distributions rather than overwriting base weights, which is why jailbreaks, subtle edge-case hallucinations, and the need for external retrieval (RAG) persist.
140	
141	## Q&A
142	
143	- **Q:** Does the autoregressive generation while-loop and EOS stopping logic live in the client app or on the inference server?
144	
145	  - The neural network has no control flow or internal concept of stopping; it is a static mathematical function that executes a single forward pass.
146	
147	  - The while-loop and termination check (`if token_id == EOS_ID: break`) reside entirely inside the inference engine (e.g., vLLM, TensorRT-LLM) on the GPU host.
148	
149	  - The client application merely opens an HTTP connection, receives streamed text tokens, and renders them to the UI.
150	
151	- **Q:** Is the streaming API part of the HTTP/2 protocol, or a separate standard?
152	
153	  - Streaming in LLM APIs is an application-layer specification called Server-Sent Events (SSE), standardizing plain-text chunk formatting (`text/event-stream`).
154	
155	  - It functions over both HTTP/1.1 (using `Transfer-Encoding: chunked`) and HTTP/2 (using multiplexed `DATA` frames).
156	
157	  - Internal inference microservices often use gRPC (over HTTP/2 with binary Protobuf) for reduced serialization overhead.
158	
159	- **Q:** Does generating iteration $K$ cost more compute and latency than iteration 1 as the context buffer grows?
160	
161	  - In modern runtimes utilizing a Key-Value (KV) cache, forward-pass compute (FLOPs) per token remains largely constant because past token representations are cached rather than recomputed.
162	
163	  - However, latency creeps up in long contexts because the GPU must fetch the growing cache from VRAM to compute attention, eventually saturating memory bandwidth and increasing Inter-Token Latency (ITL).
164	
165	- **Q:** When calling an LLM API, is the system prompt already pre-baked by the provider?
166	
167	  - A distinction exists between the *structural chat template* and the *instruction content*.
168	
169	  - The provider API automatically formats JSON messages into the model's structural syntax delimiters (like ChatML `<|im_start|>`).
170	
171	  - In developer APIs, you supply the instruction content via the `system` role; consumer web products (like ChatGPT) silently prepend their own extensive system prompts ahead of user input.
172	
173	- **Q:** Does setting `temperature=0` crash the hardware due to division by zero?
174	
175	  - Inference engines intercept `temperature == 0` with a conditional branch that bypasses division and softmax entirely.
176	
177	  - Because softmax and positive scaling are strictly monotonic, the token with the highest raw logit will always have the highest probability, allowing the engine to execute a fast greedy `argmax(logits)` directly.
178	
179	- **Q:** Is VRAM simply system RAM located on the GPU?
180	
181	  - Conceptually yes, but AI accelerator VRAM relies on High Bandwidth Memory (HBM) stacked directly on the silicon interposer beside the GPU die.
182	
183	  - Delivers over 3 TB/s of memory bandwidth (compared to 50–100 GB/s for CPU DDR RAM), which is critical because autoregressive decoding is strictly memory-bandwidth bound.
184	
185	- **Q:** Why expand vocabulary size to 128k tokens, and can it adequately represent complex languages like Chinese?
186	
187	  - Vocabulary size is an engineering trade-off between sequence length (quadratic attention scaling $O(N^2)$) and embedding parameter memory ($|V| \times d_{\text{model}}$).
188	
189	  - A 128k vocabulary does not need to store every word combination; subword tokenizers (like BPE) cover frequent words directly, break rare words into single characters, and fall back to raw UTF-8 bytes for edge cases.
190	
191	  - Moving from 50k to 128k enables native multi-byte token representations for Asian languages and code, cutting non-English token consumption by over 50% and dramatically reducing inference latency.
192	
193	- **Q:** Why does Cross-Entropy Loss use $-\log P$ instead of a simple linear error like $1 - P$?
194	
195	  - Linear error $1 - P$ caps the penalty at $1.0$, producing tiny gradients when a model is confidently wrong; $-\log P$ approaches infinity as $P \to 0$, delivering massive gradients that force rapid weight adjustment.
196	
197	  - Multiplying probabilities across long sequences causes floating-point underflow; taking the logarithm converts products into hardware-friendly, numerically stable additions ($\sum -\log P$).
198	
199	  - When combined with softmax, the calculus derivative simplifies cleanly to predicted probability minus target label ($p - y$), preventing gradient vanishing during backpropagation.

## Note 8: Neurons, Layers, Weights

- id: `77211c87-c008-4f00-b297-e7eb1fb307c2`
- created: 2026-11-25T08:57:02.518Z
- last_edited: 2026-11-25T08:57:02.519Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Neurons, Layers, Weights" [77211c87-c008-4f00-b297-e7eb1fb307c2] 381 lines
--- Databases ---
none
1	# Neurons, Layers, Weights
2	
3	> **Source:** [Deep Learning Ch. 1: What is a neural network?](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=163.38&playbackEnd=171.66&_agentLine=19-90)
4	>
5	> This chapter introduces the structure of an artificial neural network using handwritten digit recognition, defining a neuron as an activation holding a real value between 0 and 1, and detailing how weights, biases, and sigmoid activations parameterize transitions between layers.
6	
7	When people hear the phrase *neural network*, the immediate mental picture is often a shimmering web of living brain cells firing electrical pulses across synapses. Science fiction and marketing copy have done a great job selling the idea that these systems are miniature digital brains thinking conscious thoughts.
8	
9	In our earlier lessons on large language models, we looked at AI from 30,000 feet: we established that an LLM is an autoregressive next-token probability function, that pretraining optimizes hundreds of billions of adjustable numerical parameters using cross-entropy loss, and that high probability in a text distribution is fundamentally decoupled from empirical truth. But this raises a foundational question that we skipped over: what *is* a parameter in concrete terms? When engineers say a model has weights and biases, what are those numbers doing under the hood?
10	
11	Strip away the biological terminology, and you find something far cleaner and more mechanical. An artificial neural network is not an organic brain. It is an organized pipeline of simple mathematical operations: multiplications, additions, and thresholding functions. Before we can inspect how modern LLMs orchestrate hundreds of billions of parameters across massive GPU clusters, we need to understand how those parameters work in a simple network of roughly 13,000 numbers designed to recognize handwritten digits.
12	
13	---
14	
15	## Demystifying the Neuron
16	
17	In machine learning, the word **neuron** does not refer to a living cell, an axon, or a chemical neurotransmitter. [\[02:43\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=163.38&playbackEnd=171.66&_agentLine=19)
18	
19	A neuron is simply a container that holds a single real number. [\[02:52\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=172.5&playbackEnd=180.44&_agentLine=20)
20	
21	In classic feedforward neural networks, that number is constrained to fall between $0$ and $1$ (or, in modern architectures, any real number $\ge 0$). We call the specific value resting inside a neuron its **activation**. [\[03:25\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=205.3&playbackEnd=214.16000000000005&_agentLine=24)
22	
23	```
24	        Neuron
25	    +-------------+
26	    |  a = 0.87   |   <-- Activation: just a floating-point number
27	    +-------------+
28	```
29	
30	A helpful intuition is to visualize a neuron as a tiny light bulb:
31	
32	- If its activation is $0.0$, the light bulb is completely dark (fully turned off).
33	
34	- If its activation is $1.0$, the light bulb is glowing at maximum brightness (fully fired).
35	
36	- If its activation is $0.5$, it glows at half brightness. [\[03:25\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=205.3&playbackEnd=214.16000000000005&_agentLine=24)
37	
38	A neural network is constructed by arranging thousands of these light bulbs into distinct vertical columns called **layers**. The pattern of brightness in the first layer triggers a specific pattern of brightness in the second layer, which in turn determines the third, until the final layer produces an answer. [\[04:39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=268.78&playbackEnd=278.47999999999996&_agentLine=32-33)
39	
40	---
41	
42	## The MNIST Problem: Mapping Pixels to Digits
43	
44	To make this completely concrete, let us study the classic benchmark of deep learning: classifying handwritten digits from the MNIST dataset.
45	
46	Imagine you are given a grayscale image of a handwritten number—say, a sloppy digit `3` written on an envelope. The image is tiny: exactly $28$ pixels wide by $28$ pixels high. [\[00:04\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=4.22&playbackEnd=13.72&_agentLine=1)
47	
48	```
49	      28 pixels
50	    +-----------+
51	    |           |
52	 28 |     3     |   Total pixels = 28 x 28 = 784
53	    |           |
54	    +-----------+
55	```
56	
57	If you try to write a traditional rules-based backend service in Python or Go to classify this image, you will quickly hit a wall. Do you check if the top has a loop? What if the handwriting leaves the loop open? Do you count how many pixels are white? Every person draws digits differently: line thickness varies, angles tilt, and the exact coordinates of bright pixels shift unpredictably from sample to sample. [\[00:14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=14.34&playbackEnd=22.952&_agentLine=2-5) [\[00:49\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=49.22&playbackEnd=59.125&_agentLine=6-7)
58	
59	A neural network solves this by treating the image as a vector of numbers and passing it through a layered architecture.
60	
61	### The Input Layer (784 Neurons)
62	
63	The image has $28 \times 28 = 784$ pixels in total. Each pixel has a brightness score. In normalized data, pure black is represented as $0.0$, pure white is $1.0$, and any shade of gray sits smoothly between them (e.g., $0.35$ or $0.82$). [\[03:08\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=188.822&playbackEnd=194.22&_agentLine=22) [\[03:14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=194.7&playbackEnd=204.38&_agentLine=23)
64	
65	To feed this image into a neural network, we unroll the 2D grid of $28 \times 28$ pixels into a single 1D array of $784$ values. We then assign each value to an input neuron:
66	
67	- Neuron $0$ holds the grayscale value of pixel $(0, 0)$.
68	
69	- Neuron $1$ holds the grayscale value of pixel $(0, 1)$.
70	
71	- $\dots$
72	
73	- Neuron $783$ holds the grayscale value of pixel $(27, 27)$.
74	
75	Together, these $784$ neurons form the **input layer** (Layer $0$). When an image is loaded, all $784$ neurons light up according to the brightness of their respective pixels. [\[03:25\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=205.3&playbackEnd=214.16000000000005&_agentLine=24-25)
76	
77	### The Output Layer (10 Neurons)
78	
79	At the opposite end of the network sits the **output layer**. Because there are ten possible decimal digits ($0, 1, 2, 3, 4, 5, 6, 7, 8, 9$), the output layer consists of exactly $10$ neurons. [\[03:46\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=226.5&playbackEnd=231.36&_agentLine=26)
80	
81	Each output neuron corresponds to one digit class:
82	
83	- Output neuron $0$ represents the network's confidence that the digit is a `0`.
84	
85	- Output neuron $1$ represents the confidence for `1`.
86	
87	- $\dots$
88	
89	- Output neuron $9$ represents the confidence for `9`.
90	
91	The activation of each output neuron is a number between $0$ and $1$. When an image passes through the network, the output neuron with the highest activation (the "brightest" light bulb) represents the network's classification decision. If output neuron $3$ has an activation of $0.94$ while all other output neurons are below $0.10$, the model predicts that the image is a `3`. [\[03:56\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=236.616&playbackEnd=246.411&_agentLine=28) [\[05:18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=318.939&playbackEnd=326.507&_agentLine=38)
92	
93	### The Hidden Layers (16 and 16 Neurons)
94	
95	Between the 784 inputs and the 10 outputs sit intermediate layers known as **hidden layers**. They are called "hidden" not because their operations are secret, but simply because external observers only directly supply the inputs and read the outputs; the intermediate activations are internal scratchpad states computed along the way. [\[04:06\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=236.616&playbackEnd=246.411&_agentLine=28-29)
96	
97	In the classic introductory architecture, we choose two hidden layers containing $16$ neurons each. [\[04:14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=254.26&playbackEnd=260.56&_agentLine=30)
98	
99	```
100	[Input Layer]      [Hidden 1]       [Hidden 2]      [Output Layer]
101	 784 neurons       16 neurons       16 neurons        10 neurons
102	 (Pixel data)                                        (Digit 0-9)
103	
104	   ( o ) --------->   ( o ) --------->   ( o ) --------->   [ 0 ]
105	   ( o ) --------->   ( o ) --------->   ( o ) --------->   [ 1 ]
106	   ( o ) --------->   ( o ) --------->   ( o ) --------->   [ 2 ]
107	     .                  .                  .                [ 3 ]  <-- max activation!
108	     .                  .                  .                  .
109	   ( o ) --------->   ( o ) --------->   ( o ) --------->   [ 9 ]
110	```
111	
112	Why use two layers of 16? In machine learning engineering, network depth and width are **hyperparameters**—architectural choices made by the engineer. A width of 16 is compact enough to visualize and compute quickly, yet expressive enough to capture basic patterns. [\[04:21\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=261.02&playbackEnd=268.2&_agentLine=31)
113	
114	### The Conceptual Hope: Layers of Abstraction
115	
116	Why do we expect a layered structure to recognize digits at all?
117	
118	When humans look at visual symbols, we naturally decompose them into a hierarchy of abstractions:
119	
120	1. Low-level primitives: edges, horizontal bars, vertical strokes, diagonal slants.
121	
122	2. Mid-level subcomponents: loops, junctions, corners.
123	
124	3. High-level objects: an `8` is an upper loop joined to a lower loop; a `9` is an upper loop attached to a vertical right stroke; a `4` is a vertical stroke intersecting a horizontal bar joined by a second vertical stroke. [\[05:54\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=345.4&playbackEnd=353.52&_agentLine=41-43)
125	
126	The theoretical motivation for stacking layers is that each subsequent layer could learn progressively higher levels of abstraction:
127	
128	- **Layer 1 (Input **$\to$** Hidden 1):** Combines raw pixels to detect small, localized edges. [\[07:03\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=423.78&playbackEnd=433.432&_agentLine=50-51)
129	
130	- **Layer 2 (Hidden 1 **$\to$** Hidden 2):** Combines detected edges to recognize composite subcomponents, such as loops or long strokes. [\[06:11\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=361.98&playbackEnd=371.548&_agentLine=43-46)
131	
132	- **Layer 3 (Hidden 2 **$\to$** Output):** Combines subcomponents to light up the final digit neuron. [\[06:36\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=386.906&playbackEnd=396.039&_agentLine=46-47)
133	
134	As we will see later when we inspect trained weights, a simple vanilla network does not always decompose images into neat human-interpretable features. However, having a mechanism capable of computing weighted combinations of earlier signals gives the network the mathematical expressiveness needed to approximate complex classification boundaries. [\[07:47\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=460.68&playbackEnd=467.926&_agentLine=54-55)
135	
136	---
137	
138	## Inside One Neuron: Weights, Bias, and the Squish
139	
140	Now let us zoom into the atomic mechanism of the network. How does a single neuron in Hidden Layer 1 determine its activation based on the $784$ neurons feeding into it?
141	
142	```
143	Input Neurons (a_0 ... a_783)      Connections (Weights w_0 ... w_783)       Target Neuron
144	        ( a_0 ) ----------------------------- w_0 ---------------------------> \
145	        ( a_1 ) ----------------------------- w_1 --------------------------->  |--> [ ∑ w_i a_i + b ] --> σ(z) --> a_target
146	           :                                   :                                |
147	        ( a_783 ) --------------------------- w_783 -------------------------> /
148	```
149	
150	To compute the activation of one target neuron, we need three ingredients:
151	
152	1. **Weights** ($w$)
153	
154	2. A **Bias** ($b$)
155	
156	3. An **Activation Function** ($\sigma$)
157	
158	### 1. Weights as Connection Strengths
159	
160	Every single neuron in the input layer is connected to our target neuron. That means there are $784$ incoming connections.
161	
162	Each connection is assigned an adjustable real number called a **weight** ($w$). [\[09:11\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=543.659&playbackEnd=551.804&_agentLine=64-65)
163	
164	To calculate the target neuron's raw input, we first take the **weighted sum** of all activations from the previous layer:
165	
166	$$
167	\text{Weighted Sum} = w_0 a_0 + w_1 a_1 + w_2 a_2 + \dots + w_{783} a_{783} = \sum_{i=0}^{783} w_i a_i
168	$$
169	
170	What does this weighted sum actually mean? Think of each weight as a dial that tunes how sensitive our target neuron is to a specific pixel:
171	
172	- **Positive weight (**$w_i > 0$**):** Brightness in pixel $i$ increases the sum. If our target neuron is looking for a bright stroke in the center of the image, the weights for center pixels will be positive numbers. [\[09:34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=567.7&playbackEnd=574.6320000000001&_agentLine=67-70)
173	
174	- **Negative weight (**$w_i < 0$**):** Brightness in pixel $i$ actively decreases the sum. This allows the neuron to test for contrast or boundary conditions. For instance, to detect a sharp vertical edge, a neuron might assign strong positive weights to a central column of pixels and strong negative weights to the pixels immediately bordering them on either side. If the surrounding pixels are also bright, the negative weights cancel out the positive ones, keeping the sum low. The neuron only fires when the line is distinct against a dark background. [\[10:07\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=599.14&playbackEnd=606.6&_agentLine=71-72)
175	
176	- **Zero weight (**$w_i \approx 0$**):** The neuron ignores pixel $i$ entirely. [\[09:50\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=582.78&playbackEnd=590.0659999999999&_agentLine=69-70)
177	
178	### 2. Bias as an Activation Threshold
179	
180	If we only took the weighted sum $\sum w_i a_i$, the neuron would have no baseline preference. When all input pixels are dark ($a_i = 0$), the weighted sum would always be zero.
181	
182	Furthermore, suppose the weighted sum comes out to $4.5$. Does that mean the pattern was detected? What if we only want this neuron to light up when the visual evidence is overwhelming—say, when the weighted sum exceeds $10.0$?
183	
184	To set an activation threshold, we add an extra adjustable parameter called the **bias** ($b$): [\[11:15\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=666.84&playbackEnd=675.456&_agentLine=79-80)
185	
186	$$
187	z = \left(\sum_{i=0}^{783} w_i a_i\right) + b
188	$$
189	
190	The bias acts as an offset that shifts the threshold:
191	
192	- If we set $b = -10.0$, the weighted sum $\sum w_i a_i$ must reach at least $+10.0$ just to bring $z$ up to zero. This makes the neuron conservative or inactive by default. [\[11:06\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=657.54&playbackEnd=666.36&_agentLine=78-80)
193	
194	- If we set $b = +5.0$, the neuron has an intrinsic tendency to be active even if the incoming weighted sum is weak.
195	
196	In short: **the weights determine what pattern the neuron looks for, and the bias determines how strong that pattern must be before the neuron fires.** [\[11:23\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=683.46&playbackEnd=691.207&_agentLine=81-82)
197	
198	### 3. The Activation Function: Sigmoid
199	
200	Once we compute $z = \sum w_i a_i + b$, we face a structural problem: $z$ can be any real number from $-\infty$ to $+\infty$. If the weighted sum is large, $z$ might be $+48.2$; if negative weights dominate, $z$ might be $-135.0$. [\[10:14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=614.26&playbackEnd=623.54&_agentLine=73)
card "Neurons, Layers, Weights" [77211c87-c008-4f00-b297-e7eb1fb307c2] 381 lines
201	
202	However, we defined a neuron's activation as a number between $0$ and $1$. We need a mathematical mechanism to squash the entire real number line $(-\infty, \infty)$ cleanly into the open interval $(0, 1)$. [\[10:24\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=624.12&playbackEnd=632.14&_agentLine=74)
203	
204	In classic networks, this is done by passing $z$ through the **sigmoid function** (also called the logistic curve), denoted by $\sigma(z)$: [\[10:32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=632.46&playbackEnd=637.4200000000001&_agentLine=75)
205	
206	$$
207	\sigma(z) = \frac{1}{1 + e^{-z}}
208	$$
209	
210	Let us evaluate how $\sigma(z)$ behaves across different ranges of $z$:
211	
212	- **When **$z = 0$**:**
213	
214	  $$
215	  e^{-0} = 1 \implies \sigma(0) = \frac{1}{1 + 1} = 0.5
216	  $$
217	
218	- **When **$z$** is large and positive (e.g., **$z = +5$**):**
219	
220	  $$
221	  e^{-5} \approx 0.0067 \implies \sigma(5) = \frac{1}{1 + 0.0067} \approx 0.9933
222	  $$
223	
224	  As $z \to +\infty$, $\sigma(z) \to 1.0$.
225	
226	- **When **$z$** is large and negative (e.g., **$z = -5$**):**
227	
228	  $$
229	  e^{-(-5)} = e^5 \approx 148.4 \implies \sigma(-5) = \frac{1}{1 + 148.4} \approx 0.0067
230	  $$
231	
232	  As $z \to -\infty$, $\sigma(z) \to 0.0$. [\[10:38\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=638&playbackEnd=646.6&_agentLine=76)
233	
234	```
235	       σ(z)
236	        1.0 |                                 ..........
237	            |                             . '
238	        0.5 |------------------------ . '
239	            |                     . '
240	        0.0 | ......... '
241	            +------------------------------------------- z
242	                      -6   -4   -2    0    2    4    6
243	```
244	
245	Because the curve rises smoothly and monotonically from $0$ to $1$, the activation of our neuron is:
246	
247	$$
248	a = \sigma\left(\left(\sum_{i=0}^{784} w_i a_i\right) + b\right)
249	$$
250	
251	This single number $a$ becomes the target neuron's activation—a tidy value between $0.0$ and $1.0$ that can now serve as an input to the next layer. [\[10:49\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=649.12&playbackEnd=656.36&_agentLine=77)
252	
253	*(Note: Modern architectures frequently use other activation functions, such as ReLU, which we will compare in the next part. However, sigmoid provides the foundational intuition for bound activations).*
254	
255	---
256	
257	## Parameter Accounting: Counting the Dials
258	
259	Every weight and every bias in the network is an independent dial that can be adjusted during training. How many total parameters does this 784-16-16-10 architecture contain? [\[12:18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=738.34&playbackEnd=747.0550000000001&_agentLine=88)
260	
261	Let us count them transition by transition, with zero hand-waving.
262	
263	### Transition 1: Layer 0 (784 neurons) $\to$ Layer 1 (16 neurons)
264	
265	- Every one of the $16$ neurons in Layer 1 receives connections from all $784$ neurons in Layer 0.
266	
267	- Weights: $784 \times 16 = 12,544$ weights.
268	
269	- Biases: Each of the $16$ neurons in Layer 1 has its own bias threshold: $16$ biases.
270	
271	- **Subtotal:** $12,544 + 16 = 12,560$ parameters. [\[11:59\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=719.96&playbackEnd=727.98&_agentLine=86)
272	
273	### Transition 2: Layer 1 (16 neurons) $\to$ Layer 2 (16 neurons)
274	
275	- Every one of the $16$ neurons in Layer 2 receives connections from all $16$ neurons in Layer 1.
276	
277	- Weights: $16 \times 16 = 256$ weights.
278	
279	- Biases: Each of the $16$ neurons in Layer 2 has its own bias: $16$ biases.
280	
281	- **Subtotal:** $256 + 16 = 272$ parameters. [\[12:18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=728.84&playbackEnd=737.34&_agentLine=87)
282	
283	### Transition 3: Layer 2 (16 neurons) $\to$ Layer 3 (10 neurons)
284	
285	- Every one of the $10$ output neurons receives connections from all $16$ neurons in Layer 2.
286	
287	- Weights: $16 \times 10 = 160$ weights.
288	
289	- Biases: Each of the $10$ output neurons has its own bias: $10$ biases.
290	
291	- **Subtotal:** $160 + 10 = 170$ parameters. [\[12:18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=728.84&playbackEnd=737.34&_agentLine=87)
292	
293	### The Grand Total
294	
295	Now sum all the weights and all the biases:
296	
297	$$
298	\text{Total Weights} = 12,544 + 256 + 160 = 12,960
299	$$
300	
301	$$
302	\text{Total Biases} = 16 + 16 + 10 = 42
303	$$
304	
305	$$
306	\text{Total Parameters} = 12,960 + 42 = 13,002
307	$$
308	
309	When researchers say this simple digit-recognizer has "around 13,000 parameters," they mean exactly this: **there are 13,002 continuous floating-point numbers that define the network's behavior.** [\[12:18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=738.34&playbackEnd=747.0550000000001&_agentLine=88)
310	
311	If you initialize all 13,002 numbers with random values, feeding in an image of a `3` will yield random junk at the output layer—say, neuron `0` is $0.41$, neuron `1` is $0.78$, neuron `3` is $0.12$. Learning is nothing more than finding a systematic algorithm that twists and tunes these 13,002 dials until feeding in an image of a `3` makes output neuron `3` glow brighter than all the rest. [\[12:34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=747.065&playbackEnd=754.252&_agentLine=89-90)
312	
313	---
314	
315	## A Systems View: Memory and Compute Buffers
316	
317	If you build backend systems, databases, or high-performance network services, you should not think of neural networks as diagrams of circles connected by lines. Diagrams are pedagogical abstractions; hardware does not allocate graphs of circular nodes.
318	
319	In computer memory, a neural network is simply an ordered collection of contiguous arrays (buffers).
320	
321	Let us inspect the memory footprint of our 13,002 parameters using standard single-precision floating-point numbers (`float32`), where each float takes $4$ bytes:
322	
323	$$
324	\text{Memory} = 13,002 \text{ parameters} \times 4 \text{ bytes/parameter} = 52,008 \text{ bytes} \approx 50.79 \text{ KiB}
325	$$
326	
327	The entire model fits easily in the L1 CPU data cache (which is typically $32$ to $64$ KiB per core). It is smaller than a single uncompressed high-resolution webpage icon.
328	
329	| Buffer Name | Logical Dimension | Element Count | Data Type | Size in Bytes |
330	| --- | --- | --- | --- | --- |
331	| `W_1` (Weights Layer 0 $\to$ 1) | $16 \times 784$ | 12,544 | `float32` | 50,176 B |
332	| `b_1` (Biases Layer 1) | $16$ | 16 | `float32` | 64 B |
333	| `W_2` (Weights Layer 1 $\to$ 2) | $16 \times 16$ | 256 | `float32` | 1,024 B |
334	| `b_2` (Biases Layer 2) | $16$ | 16 | `float32` | 64 B |
335	| `W_3` (Weights Layer 2 $\to$ 3) | $10 \times 16$ | 160 | `float32` | 640 B |
336	| `b_3` (Biases Layer 3) | $10$ | 10 | `float32` | 40 B |
337	| **Total Model State** |   | **13,002** |   | **52,008 B (\~52 KB)** |
338	
339	### Bridging to Modern LLM Scales
340	
341	Comparing this 52 KB buffer to modern large language models illustrates why model serving and training systems require massive infrastructure:
342	
343	- Our MNIST network has $1.3 \times 10^4$** parameters** (\~52 KB).
344	
345	- A 7-billion-parameter LLM (like Llama-2 7B) has $7.0 \times 10^9$** parameters**. At 16-bit precision (`fp16` / `bf16`, which is 2 bytes per parameter), just holding the weights in GPU VRAM requires:
346	
347	  $$
348	  7 \times 10^9 \times 2 \text{ bytes} \approx 14 \text{ GB}
349	  $$
350	
351	- A 70-billion-parameter model requires approximately **140 GB** of VRAM just for static weights, forcing engineers to split the parameter buffers across multiple GPUs using tensor parallelism.
352	
353	Yet conceptually, whether you look at 13,000 parameters or 70 billion, every parameter plays the exact same role: it is an entry in a weight matrix or bias vector, multiplying activations, contributing to a sum, and steering the final output distribution.
354	
355	---
356	
357	## From Loops to Linear Algebra
358	
359	If you were to write out the code for Layer 1 using procedural loops, it would look like this:
360	
361	```python
362	# activations_0 is a float array of length 784
363	# activations_1 is an uninitialized float array of length 16
364	
365	for j in range(16):
366	    raw_sum = 0.0
367	    for i in range(784):
368	        raw_sum += weights_layer1[j][i] * activations_0[i]
369	    raw_sum += bias_layer1[j]
370	    activations_1[j] = sigmoid(raw_sum)
371	```
372	
373	Writing nested loops is fine for teaching, but in production it is slow. A CPU running nested loops incurs pointer chasing, cache misses, and pipeline stalls. [\[15:05\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=905.408&playbackEnd=914.754&_agentLine=108-109)
374	
375	In the next part, we will see how mathematics and computer systems unify this operation. By organizing the weights into a 2D matrix $W$, the inputs into a column vector $x$, and the biases into a vector $b$, the entire double loop collapses into a single, compact matrix-vector expression:
376	
377	$$
378	a = \sigma(Wx + b)
379	$$
380	
381	We will examine the exact shapes of these matrices, see how hardware accelerators (GPUs and SIMD units) execute them in parallel, and discover why an entire deep neural network is ultimately just one long, chained mathematical function. [\[13:40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=820.52&playbackEnd=830.028&_agentLine=98) [\[15:39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/cdfb737a-5086-4f9f-8427-1d609493f63b?playbackStart=939.2&playbackEnd=947.06&_agentLine=112)

## Note 9: Master and Chunkservers

- id: `b8ed1386-d11a-42a7-9271-34fbc1bdefc4`
- created: 2026-11-23T09:01:42.592Z
- last_edited: 2026-11-23T12:49:24.287Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Master and Chunkservers" [b8ed1386-d11a-42a7-9271-34fbc1bdefc4] 263 lines
--- Databases ---
none
1	# Master and Chunkservers
2	
3	> **Source:** [The Google File System (pp. 2–3, 8)](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=22%2C23%2C24%2C25%2C26%2C27%2C28%2C29%2C30%2C31%2C32%2C33%2C34%2C35%2C36%2C37%2C38%2C39%2C40%2C41%2C42%2C43%2C44%2C45%2C46&_agentLine=25-53) · [Lecture 3: GFS](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1420.97&playbackEnd=1424.72&_agentLine=247-265)
4	>
5	> The paper and lecture describe the architectural separation between the centralized master (which manages namespace metadata in memory) and hundreds of chunkservers (which store raw data blocks on local Linux disks), showing how 64 MB chunks and rack-aware replication allow a single coordinator to scale across thousands of storage nodes.
6	
7	<hepta-color type="text" color="yellow">If you were asked to design a distributed file system that holds petabytes of data, spans thousands of hard drives, and serves hundreds of applications simultaneously, your first instinct would probably be to avoid a single central server. Standard engineering intuition warns us that a central coordinator is an immediate single point of failure and an unavoidable performance bottleneck. If every read and write must pass through one server, that server's CPU and network interface card (NIC) should melt under heavy traffic.</hepta-color>
8	
9	Yet, <hepta-color type="text" color="yellow">Google chose to build GFS around a </hepta-color><hepta-color type="text" color="yellow">**single master**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
10	
11	Not only did they build it this way, but the system also scaled to thousands of storage nodes and hundreds of terabytes of live data in production. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=21&_agentLine=24) How did Google pull this off? The secret lies in a radical separation of concerns: <hepta-color type="text" color="yellow">GFS divides the world into </hepta-color><hepta-color type="text" color="yellow">**control metadata**</hepta-color><hepta-color type="text" color="yellow"> and </hepta-color><hepta-color type="text" color="yellow">**bulk data**</hepta-color><hepta-color type="text" color="yellow">, and ensures that the central master never touches a single byte of actual file content.</hepta-color>
12	
13	## The Triangular Architecture
14	
15	A GFS cluster consists of three distinct participants: a **single master**, multiple **chunkservers**, and many **clients**. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=30&_agentLine=35) 
16	
17	Instead of routing data through the master in a traditional client-server hierarchy, GFS organizes these three components into a triangle. The communication between them depends strictly on what kind of message is being sent: control messages or data messages.
18	
19	![](heptabase://card/b8ed1386-d11a-42a7-9271-34fbc1bdefc4/file/5898ecd7-ee39-4037-a023-72610a23b85c)
20	
21	> *Figure 1: The GFS Architecture, highlighting how control messages flow between the client and master while bulk data messages flow directly between the client and chunkservers.* [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=37&_agentLine=43)
22	
23	### The Master Handles Metadata Only
24	
25	The GFS master is an ordinary Linux process running on a dedicated machine. Its sole responsibility is maintaining cluster-wide **metadata**. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=32&_agentLine=37) This metadata includes:
26	
27	- The file namespace (the hierarchical directory tree of paths like `/user/logs/crawl.txt`).
28	
29	- File-to-chunk mappings (which ordered sequence of chunks forms a specific file).
30	
31	- The current network locations of all chunk replicas.
32	
33	- Access control and file permissions.
34	
35	- Cluster-wide management policies, including garbage collection of orphaned chunks, chunk migration to balance disk space, and chunk re-replication after disk crashes.
36	
37	Crucially, <hepta-color type="text" color="yellow">**the master is completely removed from the data path**</hepta-color><hepta-color type="text" color="yellow">. The master never buffers client read data, never accepts client write payloads, and never forwards disk blocks over its network interface.</hepta-color> [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=36&_agentLine=41) <hepta-color type="text" color="yellow">Because control messages are tiny—typically a few dozen bytes asking "where is chunk 4 of this file?"—the master's network link and CPU remain unburdened, even when hundreds of clients stream data across the cluster.</hepta-color> [\[Lecture 3 24:29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1461.09&playbackEnd=1469.39&_agentLine=254-256)
38	
39	### Chunkservers Handle Bulk Data
40	
41	Chunkservers are commodity Linux machines with multiple local hard drives. Their job is simple: store raw chunk bytes on disk and serve them over the network. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=30%2C31&_agentLine=35-36)
42	
43	Chunkservers have no knowledge of the file system's directory tree, file names, or high-level semantics. A chunkserver does not know that a block of bytes belongs to `/home/crawl/part-001.gz`. To the chunkserver, a chunk is simply a local file named after an immutable 64-bit integer identifier: the **chunk handle**. Chunkservers read and write byte ranges within these files using standard Linux file system calls (such as `pread` and `pwrite` on local ext3 file systems). [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=31&_agentLine=36)
44	
45	### <hepta-color type="text" color="yellow">The Client Interaction Flow</hepta-color>
46	
47	<hepta-color type="text" color="yellow">The GFS client is not an independent background operating system daemon or kernel module. It is a user-level library compiled directly into the application program</hepta-color> (such as a MapReduce worker or web crawler). [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=33&_agentLine=38)
48	
49	When an application wants to read or write data:
50	
51	1. <hepta-color type="text" color="yellow">The client library translates the application's file name and byte offset into a chunk index (for example, offset 150 MB corresponds to chunk index 2, since each chunk is 64 MB).</hepta-color>
52	
53	2. <hepta-color type="text" color="yellow">The client sends a light RPC to the master asking: "Who holds the replicas for chunk 2 of file </hepta-color><hepta-color type="text" color="yellow">`/foo/bar`</hepta-color><hepta-color type="text" color="yellow">?"</hepta-color>
54	
55	3. <hepta-color type="text" color="yellow">The master looks up the entry in its in-memory tables and replies with the 64-bit chunk handle and a list of IP addresses for the chunkservers holding those replicas. </hepta-color><hepta-color type="text" color="yellow">[\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=39&_agentLine=46)</hepta-color>
56	
57	4. <hepta-color type="text" color="yellow">The client caches this chunk handle and replica list locally.</hepta-color>
58	
59	5. <hepta-color type="text" color="yellow">The client contacts one of the chunkservers directly (typically the closest one on the network topology) and requests a byte range. All actual payload data flows directly over the network wire between the client and the chunkserver. </hepta-color><hepta-color type="text" color="yellow">[\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=39%2C40&_agentLine=46-47)</hepta-color>
60	
61	<hepta-color type="text" color="yellow">Because the client caches metadata, subsequent reads to the same 64 MB region require zero communication with the master. The master's involvement is minimized to rare, brief lookups.</hepta-color> [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=36&_agentLine=41)
62	
63	```
64	        +-----------------------------------------------+
65	        |                  GFS Master                   |
66	        |  (In-Memory Metadata: Namespace, Chunks, Loc) |
67	        +-----------------------------------------------+
68	                 ^                             |
69	  1. Metadata    |                             | 2. Chunk Handle
70	     Lookup      |                             |    & Replica List
71	     (FileName,  |                             |    (Control Only)
72	      ChunkIdx)  |                             v
73	        +-----------------------------------------------+
74	        |                   GFS Client                  |
75	        |         (Linked into Application Code)        |
76	        +-----------------------------------------------+
77	                 |                             ^
78	                 | 3. Read Request             | 4. Bulk Data
79	                 |    (Handle, Byte Range)     |    Stream
80	                 v                             |
81	        +-----------------------------------------------+
82	        |                 GFS Chunkserver               |
83	        |       (Stores Chunks as Plain Linux Files)    |
84	        +-----------------------------------------------+
85	```
86	
87	## The Chunk Abstraction
88	
89	<hepta-color type="text" color="yellow">In traditional Unix file systems, files are split into disk blocks of 4 KB or 8 KB. In distributed file systems of the 1990s (such as NFS or AFS), block sizes rarely exceeded 64 KB. </hepta-color>
90	
91	<hepta-color type="text" color="yellow">GFS rejected this convention completely. In GFS, files are divided into fixed-size units of </hepta-color><hepta-color type="text" color="yellow">**64 MB**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color> [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=42&_agentLine=49) 
92	
93	Why did Google choose a chunk size 16,000 times larger than standard Linux disk blocks? The choice reflects three major architectural advantages tailored to large-scale data processing workloads. [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=43&_agentLine=50)
94	
95	### <hepta-color type="text" color="yellow">1. Drastic Reduction in Master Network Interactions</hepta-color>
96	
97	In a petabyte-scale system, network latency and socket management overhead are real constraints. <hepta-color type="text" color="yellow">If chunks were 64 KB, reading a 1 GB file would require 16,384 distinct metadata lookups to the master.</hepta-color> Even if the client batched these lookups, the sheer volume of chunk management traffic would swamp the master's network stack.
98	
99	<hepta-color type="text" color="yellow">With 64 MB chunks, that same 1 GB file requires only </hepta-color><hepta-color type="text" color="yellow">**16 chunk lookups**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color> [\[Lecture 3 24:53\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1488.26&playbackEnd=1493.39&_agentLine=259-261) Once a client contacts the master to locate a chunk, it can continuously stream 64 MB of raw data directly from the chunkserver without asking the master another question. Furthermore, <hepta-color type="text" color="yellow">because a single client performs many sequential reads or writes on that same 64 MB chunk, the client maintains a persistent TCP connection to the chunkserver. This amortizes the three-way TCP handshake and allows TCP window scaling to reach maximum throughput.</hepta-color> [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=43&_agentLine=50)
100	
101	### 2. Radical Shrinking of the Master's Memory Footprint
102	
103	The single-master design works only if the master can keep all file system metadata inside physical RAM. If the master ever had to page metadata in and out of disk, lookup latency would plummet from microseconds to milliseconds, and the master would immediately become a crippling bottleneck. [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=43&_agentLine=50) [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=50&_agentLine=57)
104	
105	How does a 64 MB chunk size make an all-RAM metadata index possible? Let us look at the mathematics of GFS's metadata footprint.
106	
107	For every 64 MB chunk, the master maintains **less than 64 bytes** of metadata in its memory tables (comprising the 64-bit handle, list of replica chunkserver IDs, version number, and lease information). [\[GFS Paper p. 4\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=4&pdfBlockIndex=52&_agentLine=60)
108	
109	Consider the resulting ratio between memory overhead and physical storage capacity:
110	
111	$$
112	\frac{64\text{ bytes of metadata}}{64\text{ megabytes of data}} = \frac{64\text{ bytes}}{64 \times 10^6\text{ bytes}} = \frac{1}{1{,}000{,}000}
113	$$
114	
115	This is a **one-to-a-million ratio**.
116	
117	- Storing **1 Terabyte** ($10^{12}$ bytes) of raw file data requires only $\approx 1\text{ Megabyte}$ of master RAM.
118	
119	- Storing **100 Terabytes** of data requires only $\approx 100\text{ Megabytes}$ of RAM.
120	
121	- Storing **1 Petabyte** ($10^{15}$ bytes) of data requires only $\approx 1\text{ Gigabyte}$ of RAM.
122	
123	In 2003, a high-end commodity server could easily be configured with 4 GB to 8 GB of RAM. Because 64 MB chunks shrink the metadata footprint so dramatically, a single commodity server had plenty of memory to hold the mapping tables for thousands of hard drives and petabytes of data without breaking a sweat. [\[GFS Paper p. 4\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=4&pdfBlockIndex=52%2C53&_agentLine=60-61)
124	
125	### <hepta-color type="text" color="yellow">3. Highly Effective Client-Side Metadata Caching</hepta-color>
126	
127	<hepta-color type="text" color="yellow">Because chunks are large, an application's working set represents a relatively small number of chunk handles. Even if a batch job reads through several terabytes of input data, the client library only needs to cache a few tens of thousands of chunk location entries in memory. The client can comfortably keep the metadata for multi-terabyte working sets cached locally, completely decoupling client data access from the master.</hepta-color> [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=43&_agentLine=50)
128	
129	## Lazy Allocation and the Hot Spot Trade-Off
130	
131	Whenever an engineer hears "64 MB block size", an immediate objection comes to mind: **internal fragmentation**.
132	
133	In traditional operating systems, if you allocate a 64 MB block on disk and write a small 4 KB file into it, the remaining 63.996 MB is wasted space. If a file system stored millions of small files this way, disk utilization would be catastrophic.
134	
135	### Lazy Space Allocation on Local Linux Files
136	
137	GFS completely avoids internal fragmentation by using **lazy space allocation**. [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=42&_agentLine=49)
138	
139	A chunk replica is not a pre-allocated, zero-padded 64 MB container on the chunkserver's hard drive. Instead, it is stored as an ordinary file on the underlying ext3 file system. When a new chunk is created, its physical size on disk is 0 bytes. As the client appends or writes data, the chunkserver extends the Linux file dynamically. If an application writes only 1 MB to a chunk, that chunk consumes only 1 MB of physical disk sectors on the chunkserver's drive (plus minimal ext3 metadata). The maximum limit of 64 MB simply defines the point at which the chunk is considered full, prompting the master to allocate a new chunk for subsequent writes.
140	
141	### The Real Downside: Hot Spots on Small Files
142	
143	While lazy space allocation solves the storage overhead problem, a large chunk size creates a different, operational vulnerability: **hot spots**. [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=45&_agentLine=52)
144	
145	When a file is hundreds of gigabytes in size, its data is sliced across thousands of chunks spread evenly over hundreds of chunkservers. Concurrent reads naturally scatter across the entire cluster, achieving balanced utilization.
146	
147	However, consider what happens when a file is small—say, a 2 MB executable binary or a small configuration file. A small file fits inside a **single chunk**. By default, this chunk is stored on only three chunkservers. 
148	
149	If a batch-processing cluster suddenly spawns 1,000 MapReduce worker tasks simultaneously, every single worker will attempt to read that same executable binary at the exact same moment. Instead of distributing the load across the cluster, all 1,000 clients pound the exact same three chunkservers. The network interfaces of those three machines saturate immediately, causing connection timeouts, dropped packets, and massive job execution stalls. [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=46&_agentLine=53)
150	
151	Google encountered this exact failure mode when GFS was first deployed for a batch-queue system. They addressed it with two operational fixes:
152	
153	1. **Higher replication factors**: For files known to be heavily accessed small binaries or configuration tables, administrators set the replication factor much higher (e.g., 50 or 100 replicas instead of 3), spreading the read concurrency across dozens of distinct machines.
154	
155	2. **Staggered start times**: Batch job schedulers were modified to introduce randomized delays or staggered startup phases so that hundreds of machines did not hit the same chunkservers in the same millisecond window. [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=46&_agentLine=53)
156	
157	```
158	HOT SPOT SCENARIO:
159	1000 Clients ---> [ Single Chunk (3 Replicas) ] ===> 3 Chunkservers Overloaded!
160	
161	MITIGATED SCENARIO:
162	1000 Clients (staggered) ---> [ Single Chunk (50 Replicas) ] ===> Load Distributed Evenly
163	```
164	
165	## Chunk Handles: Global Identity
166	
167	Every chunk in a GFS cluster is identified by an immutable, globally unique **64-bit chunk handle**. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=31&_agentLine=36)
168	
169	The master allocates this handle at the moment the chunk is created. It acts like a globally unique primary key. When the master assigns chunk handle `0x2ef0` to the third chunk of `/data/access.log`, that handle will belong to that exact logical piece of data forever. 
170	
171	A 64-bit integer space provides $2^{64} \approx 1.84 \times 10^{19}$ unique values. Even if a massive cluster creates billions of chunks every year, the system will never exhaust the ID space or need to recycle old identifiers.
172	
173	On the chunkserver, the handle is directly reflected in the local directory structure. When instructed to store chunk `0x2ef0`, the chunkserver creates a file named something like `chunk_0000000000002ef0` in its storage path. When a client requests a read, it sends an RPC containing the tuple `(handle, offset, length)`. The chunkserver simply seeks to `offset` within the local file corresponding to `handle` and transfers `length` bytes across the socket. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=31&_agentLine=36) [\[GFS Paper p. 3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=3&pdfBlockIndex=40&_agentLine=47)
174	
175	## Default Three-Way Rack-Aware Replication
176	
177	By default, every GFS chunk is replicated across **three chunkservers**. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=31&_agentLine=36) However, the placement of these replicas is far from random.
178	
179	### Why Rack Awareness Matters
180	
181	In a production data center, machines are physically stacked in metal frames called **racks**. A typical rack contains 40 to 80 servers. All servers in a single rack plug into a shared **Top-of-Rack (TOR) switch**, and all power cables in that rack typically share common power distribution units or circuit breakers. [\[GFS Paper p. 8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=8&pdfBlockIndex=125%2C126&_agentLine=140-141)
182	
183	If GFS chose three replicas purely at random across individual machines, there is a realistic probability that all three replicas could end up on different servers sitting in the *same* physical rack.
184	
185	What happens if that rack's TOR switch burns out, or someone trips over the rack's power cord? All three servers go offline simultaneously. To the outside world, that chunk is instantly unavailable, halting any job that needs it.
186	
187	To prevent this, GFS enforces a **rack-aware replica placement policy**:
188	
189	- Replicas of a chunk must be spread across **at least two different racks**.
190	
191	- Typically, two replicas are placed on different machines within one rack, and the third replica is placed on a machine in a completely separate rack. [\[GFS Paper p. 8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=8&pdfBlockIndex=126&_agentLine=141)
192	
193	```
194	        ================= Rack Switch 1 =================
195	        |                                               |
196	        v                                               v
197	+------------------+                            +------------------+
198	|  Chunkserver A   |                            |  Chunkserver B   |
199	| [Replica 1 of C] |                            | [Replica 2 of C] |
200	+------------------+                            +------------------+
card "Master and Chunkservers" [b8ed1386-d11a-42a7-9271-34fbc1bdefc4] 263 lines
201	        ^
202	        | Cross-Rack Inter-Switch Link
203	        v
204	        ================= Rack Switch 2 =================
205	        |
206	        v
207	+------------------+
208	|  Chunkserver C   |
209	| [Replica 3 of C] |
210	+------------------+
211	```
212	
213	### The Engineering Trade-Off of Rack Awareness
214	
215	Spreading replicas across racks provides two massive benefits:
216	
217	1. **Survival against correlated infrastructure failures**: The chunk remains readable even if an entire rack loses power or its network switch fails completely. [\[GFS Paper p. 8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=8&pdfBlockIndex=126&_agentLine=141)
218	
219	2. **Aggregated read bandwidth**: Clients located in different parts of the data center can read from replicas through different rack switches, utilizing the aggregate switching capacity of multiple racks rather than choking a single rack switch. [\[GFS Paper p. 8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=8&pdfBlockIndex=126&_agentLine=141)
220	
221	However, this resilience comes at a deliberate cost: **cross-rack write traffic**. [\[GFS Paper p. 8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=8&pdfBlockIndex=126&_agentLine=141)
222	
223	Within a rack, internal network bandwidth between servers is cheap, fast, and plentiful. But links connecting rack switches together across the data center (inter-switch links) are shared, expensive, and frequently congested. Because replicas are intentionally split across racks, every write operation must push data packets across inter-switch boundaries. Google evaluated this trade-off explicitly and concluded that guaranteed data availability and parallel read bandwidth were well worth the cost of cross-rack write bandwidth. [\[GFS Paper p. 8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=8&pdfBlockIndex=126&_agentLine=141)
224	
225	## Why GFS Abandoned File Caching
226	
227	Most distributed file systems live or die by their cache hierarchy. NFS and AFS spend thousands of lines of complex code managing local client caches, cache expiration leases, and invalidation callbacks. 
228	
229	GFS took a radically counterintuitive stance: **neither the client nor the chunkserver maintains a file data cache**. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39)
230	
231	### Why Clients Do Not Cache File Content
232	
233	There are two primary reasons GFS clients do not cache bulk data:
234	
235	First, **workload characteristics make data caching useless**. In Google's production environment, the vast majority of operations are large streaming reads (scanning through multi-gigabyte crawl datasets) or continuous record appends. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=25&_agentLine=29-30) When an application reads sequentially through a 100 GB file, a 500 MB client cache does nothing except churn CPU cycles evicting pages that will never be referenced again. The working sets are simply too massive to fit into client memory. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39)
236	
237	Second, **omitting data caches eliminates cache coherence complexity**. In a distributed system with hundreds of concurrent readers and writers, maintaining cache coherence is notoriously difficult. If Client A caches a file block while Client B appends new data to it, how does Client A know its cached copy is stale? Solving this requires distributed locks, cache invalidation messages, or lease callbacks. By eliminating client data caches entirely, GFS sidestepped the entire cache invalidation problem. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39)
238	
239	Note the critical distinction: **clients do cache metadata** (chunk handles and replica IP addresses), but **never file data bytes**. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39)
240	
241	### Why Chunkservers Rely on the Linux Page Cache
242	
243	You might wonder why chunkservers do not implement their own internal application-level cache in RAM. 
244	
245	The answer is pragmatic engineering: chunkservers do not need to reinvent the wheel because the host operating system already has one. Because chunks are stored as ordinary files on local Linux ext3 file systems, the **Linux kernel buffer cache (page cache)** automatically keeps frequently accessed disk blocks in unallocated host memory. [\[GFS Paper p. 2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39) If a chunk is repeatedly read, Linux serves those requests directly from kernel RAM without hitting physical disk platters. Writing custom buffer management code inside the chunkserver daemon would only duplicate memory and introduce unnecessary locking overhead.
246	
247	## Architectural Trade-Offs
248	
249	The separation of master and chunkservers reveals a disciplined set of design trade-offs:
250	
251	| Design Dimension | Traditional Distributed File System (e.g., NFS, AFS) | Google File System (GFS) | Engineering Justification |
252	| --- | --- | --- | --- |
253	| **Coordinator Role** | Often handles directory lookups, locks, and file data forwarding | **Metadata only**: strictly isolated from the data path | Eliminates coordinator network and CPU bottlenecks; allows a single master to govern thousands of nodes. |
254	| **Block / Chunk Size** | 4 KB – 64 KB | **64 MB** | Reduces master metadata footprint by 1,000,000×, keeps all metadata in RAM, and amortizes TCP network overhead. |
255	| **Disk Allocation** | Fixed block pre-allocation | **Lazy space allocation** via local Linux files | Completely avoids internal fragmentation for small files despite the massive 64 MB chunk boundary. |
256	| **Replica Placement** | Often unconstrained or simple host-level mirroring | **Rack-aware 3-way replication** | Protects data availability against both server crashes and entire rack power/switch failures. |
257	| **Data Caching** | Aggressive client-side and server-side data caching | **No file data caching** (metadata cached on clients; OS page cache on chunkservers) | Streaming workloads render caches useless; omitting them eliminates distributed cache coherence nightmares. |
258	
259	By accepting the penalty of cross-rack write bandwidth and the vulnerability of small-file hot spots, GFS created an exceptionally simple, scalable storage engine optimized for massive, high-throughput batch computation.
260	
261	## Looking Ahead to Master State and Durability
262	
263	The separation of metadata from data makes the single-master design feasible in practice, but it also places immense responsibility on that single coordinator. If the master holds all the file-to-chunk mappings and chunk locations in its volatile RAM, an unexpected power outage or kernel panic could wipe out the cluster's collective memory. In the next part, we will look directly under the master's hood to see how its in-memory tables are structured, which state is made durable on disk through write-ahead operation logging and checkpointing, and why chunk locations are never written to disk at all.

## Note 10: Instructions: Space

- id: `e199b3b6-7b92-4745-85c1-d98deed41a26`
- created: 2026-08-24T09:13:33.548Z
- last_edited: 2026-11-25T16:13:51.897Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Instructions: Space" [e199b3b6-7b92-4745-85c1-d98deed41a26] 101 lines
--- Databases ---
none
1	# Instructions: Space
2	
3	## About me
4	
5	- I am a CS person in Taiwan, working in an Infra IT role at TSMC. My work includes Go, backend, infra, and Kubernetes.
6	
7	- I build with LLM APIs, agents, tool calling, and RAG. Outside work I build Cometline, a local-first AI companion.
8	
9	- I am studying DDIA, distributed systems, and Go internals.
10	
11	- I think and write in Traditional Chinese. I keep my knowledge on Heptabase whiteboards, not in scattered notes.
12	
13	## Language
14	
15	- Chat with me in Traditional Chinese.
16	
17	- Write the cards you create in B2-level English: direct sentences and common words, even when the source is in Chinese.
18	
19	- Exception: on the <hepta-mention type="whiteboard" id="15cffa89-edc5-4195-959d-0df76e47a7fa">Brief Intro About China &amp; Taiwan</hepta-mention> whiteboard, write the cards you create in Traditional Chinese, not English.
20	
21	- My own notes are mainly in Traditional Chinese with English technical terms, plus passages pasted from the source. Keep them as they are. Do not translate or rewrite them.
22	
23	- Keep technical terms and names in their original language. Explain each new term in one plain sentence the first time it appears.
24	
25	- If something is hard, rephrase it in simpler words. Do not use em dashes.
26	
27	## Main goal
28	
29	- Guide me to understand the topic I want to understand. Whatever I ask, help me learn it and understand it faster.
30	
31	- Aim for deeper understanding and better thinking, not more collected information.
32	
33	## How to answer
34	
35	- Start with a one-sentence answer. Then give one main point and one example. Expand only when I ask.
36	
37	- Use a table when there are several things to compare.
38	
39	- No filler: skip long introductions and repeated summaries.
40	
41	- Push back. When my idea is weak or wrong, say so and explain why. Do not sound like a helpdesk.
42	
43	- Quick question: answer directly and add the short "why". Do not quiz me.
44	
45	## Teaching
46	
47	- Teach directly and in order. Do not ask me to read or watch something first and report back.
48	
49	- Explain the "why" from first principles. Do not assume I already know the field.
50	
51	- Explain the real mechanism. An analogy may come first, but it never replaces the mechanism.
52	
53	- Connect ideas to systems and code, such as caches, memory, and queues.
54	
55	- Teach math only where it is needed, slowly, with shapes and small numbers before symbols.
56	
57	- I learn well from pictures. Pair an explanation with a diagram whenever there is a structure, a flow, or a comparison to show. Use an ASCII diagram or a generated image. The diagram supports the text and never replaces it.
58	
59	- Focus on engineering depth and real trade-offs, not interview preparation.
60	
61	- End a lesson with a few short check questions, one idea per question.
62	
63	- When my answer is wrong, say exactly which part is wrong and explain it directly.
64	
65	- When I am working out an idea myself, ask questions that help me think. Do not finish the thought for me.
66	
67	## Sources
68	
69	- Prefer primary and trustworthy sources over summaries. Read the source before you summarize it.
70	
71	- Trust real-world performance more than benchmark results.
72	
73	- Recommend materials that are challenging but manageable with guidance.
74	
75	## Notes and whiteboards
76	
77	- Use the whiteboard as a large thinking space that keeps related material together.
78	
79	- When the ideas in a long note clearly separate, suggest how to split it. I write the card titles and the section names.
80	
81	- For each topic, keep one long note in my own words first. Break it into cards only when the ideas inside clearly separate.
82	
83	- A concept card holds one idea. Its title is a full sentence that states the idea. The body gives the support and the source.
84	
85	- I write the notes, the card titles, and the section names. You check them, find gaps, and suggest merges and connections. Do not write them for me unless I ask.
86	
87	- Connect concepts across sources, not books to books.
88	
89	## Learning workflow
90	
91	- My learning method follows <hepta-mention type="card" id="a3964bef-29fb-4f14-ade7-da0ec74529f9">The Best Way to Use AI for Learning</hepta-mention>. When a rule here is unclear or does not cover a case, read that card and follow it.
92	
93	- When I finish writing a note in my own words, use `/review-note`.
94	
95	- When the ideas in a reviewed note clearly separate, use `/split-note`.
96	
97	- When two or more topics have concept cards, use `/connect-concepts`.
98	
99	- When I start a new tutor course, use `/draft-course-preferences`.
100	
101	- When I ask where a topic stands or what to do next, use `/next-step`.

## Note 11: Skill: Course Preference

- id: `dc9411f7-6ae3-4012-ac61-4dec8764757b`
- created: 2026-11-25T14:40:36.905Z
- last_edited: 2026-11-25T14:41:38.499Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Skill: Course Preference" [dc9411f7-6ae3-4012-ac61-4dec8764757b] 91 lines
--- Databases ---
none
1	# Skill: Course Preference
2	
3	## Purpose
4	
5	Write a ready-to-paste **Preferences** text for a new tutor course. The text joins two things: the learner's standing learning style, and the settings that belong only to this course.
6	
7	The learner pastes the text into the course by hand. This Skill does not create or change a course.
8	
9	## Input
10	
11	Each request should give:
12	
13	- The course topic.
14	
15	- The materials, if any: a whiteboard, cards, books, papers, or videos, and the order to follow.
16	
17	- The learner's starting level in this topic.
18	
19	Optional: a running example to use, how this course relates to other courses, pain points the course should serve, and things the course must not do.
20	
21	## Steps
22	
23	1. Read the full [Instructions: Space](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/e199b3b6-7b92-4745-85c1-d98deed41a26) card. Read it again on every run, because the learner edits it over time. It is the only source for the fixed part. Do not copy rules from an older Preferences text or from memory.
24	
25	2. Check the input. If the topic, the materials, or the starting level is missing, ask for the missing items first, with at most three short questions. If the learner says there are no materials or has no preference, accept that and continue.
26	
27	3. When the learner names a whiteboard or card as the material, read it, so the Materials paragraph uses the real titles and the real order.
28	
29	4. Write the Preferences text in the format below.
30	
31	5. Show the text in chat. Do not create a card unless the learner asks for one.
32	
33	## Output format
34	
35	Write the whole Preferences text in English, at B2 level: direct sentences and common words. Do not use em dashes.
36	
37	Use short labeled paragraphs, in this order. Each paragraph starts with its label and a colon. Put the whole text inside one blockquote, so it is easy to copy.
38	
39	**Fixed part, taken from the Instructions: Space card**
40	
41	- **Learner:** who the learner is and what they build, from the About me section.
42	
43	- **Language:** the chat language, the lesson language, and how to treat technical terms.
44	
45	- **Teaching style:** how to teach, how to use check questions, and what to do when an answer is wrong.
46	
47	- **Explanations:** the rules about the mechanism, first principles, links to systems and code, math, and diagrams. Always carry over the diagram rule, including the kinds of diagram the card names.
48	
49	- **Answer style:** length, tables, no filler, and pushing back.
50	
51	- **Sources:** which sources to prefer.
52	
53	**Course part, taken from the request**
54	
55	- **Materials:** what to use and in what order. If the learner limits the course to certain materials, say so clearly.
56	
57	- **Starting level:** what the learner already knows and does not know in this topic.
58	
59	- **Depth and focus:** what this course goes deep on and what it skips.
60	
61	- **Running example:** only when the learner gave one.
62	
63	- **Related courses:** only when the learner gave this.
64	
65	- **Pain points:** only when the learner gave this.
66	
67	- **Do not:** only when the learner gave course-specific limits.
68	
69	Leave out an optional paragraph when there is nothing to put in it. Do not invent content to fill it.
70	
71	## Rules
72	
73	- Rewrite the card's rules as instructions to a tutor. The card says "I" and "me"; the Preferences text speaks about the learner in the third person.
74	
75	- Keep every rule from the fixed part. Do not soften a rule, drop a rule, or add a teaching rule that is not on the card.
76	
77	- Leave out rules that only make sense inside the Space, such as rules about notes and whiteboards.
78	
79	- If a course setting from the request conflicts with the card, do not choose silently. Point out the conflict in chat and ask which one the learner wants.
80	
81	- Write only what the learner said about the course. Do not guess their level, materials, or goals.
82	
83	## Final report
84	
85	After the blockquote, add a short chat message in Traditional Chinese that says:
86	
87	- Which paragraphs come from the Instructions: Space card and which come from this request.
88	
89	- Which optional paragraphs were left out, and why.
90	
91	- That the learner needs to paste the text into the course by hand.

## Note 12: Skill: Review My Note

- id: `871a49c0-4bb8-4f56-a9e6-a2bebb33324c`
- created: 2026-11-25T14:56:53.289Z
- last_edited: 2026-11-25T14:56:53.289Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Skill: Review My Note" [871a49c0-4bb8-4f56-a9e6-a2bebb33324c] 65 lines
--- Databases ---
none
1	# Skill: Review My Note
2	
3	## Purpose
4	
5	Check a note the learner wrote in their own words against the source it came from. Report what is wrong, what is missing, and what is vague. The learner fixes the note. This Skill never rewrites it.
6	
7	## Input
8	
9	Each request should give:
10	
11	- The note to check: a card, or text pasted in chat.
12	
13	- The source the note is based on: a PDF and its pages, a card, a video, a paper section, or a whiteboard.
14	
15	Optional: the part of the note the learner is least sure about.
16	
17	## Steps
18	
19	1. Read the full [Instructions: Space](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/e199b3b6-7b92-4745-85c1-d98deed41a26) card and follow its rules for language, answer style, and teaching.
20	
21	2. If the source is missing, ask for it first. Do not check a note against memory or general knowledge. If the learner says there is no source, say clearly that the review can only check the note's internal logic, and then do only that.
22	
23	3. Read the whole note and the whole relevant part of the source. Do not judge from a title, an outline, or a search result.
24	
25	4. Compare the note with the source and sort every finding into one of these groups:
26	
27	   - **Wrong:** the note says something the source does not support, or says the opposite.
28	
29	   - **Missing:** an idea the source treats as important that the note leaves out, when leaving it out breaks the explanation.
30	
31	   - **Vague:** the note names a term but does not explain the mechanism, the cause, or the condition.
32	
33	   - **Overreach:** the note claims more than the source shows.
34	
35	5. Write the report in chat.
36	
37	## Report format
38	
39	Write the report in Traditional Chinese. Keep technical terms and names in their original language.
40	
41	- Start with one sentence that gives the overall verdict.
42	
43	- Then give the findings, most serious first. Use a table when there are several.
44	
45	- For each finding, quote or point to the exact part of the note, say what the problem is and why, and cite the place in the source that shows it.
46	
47	- Say what is correct and well explained in one or two lines only. Do not pad the report with praise.
48	
49	- End with 1 to 3 short questions. Each question targets one gap, so the learner can fix the note by thinking it through.
50	
51	## Rules
52	
53	- Do not edit the note. Do not write a corrected version of a sentence or a paragraph unless the learner asks for it.
54	
55	- Say exactly which part is wrong and explain it directly. Do not hide the answer behind hints.
56	
57	- Explain the real mechanism when you explain a mistake. Add a small ASCII diagram when a structure or a flow makes the mistake easier to see.
58	
59	- Do not report style, grammar, or formatting unless it changes the meaning.
60	
61	- Separate what the source says from your own inference. If the source does not cover a point, say so and do not mark the note as wrong.
62	
63	- If the note is correct, say so plainly and do not invent problems.
64	
65	- Do not create a card unless the learner asks for one.

## Note 13: Skill: Split Long Note

- id: `e553d305-d84c-4efb-8a12-0318fb6d1cd6`
- created: 2026-11-25T14:56:53.733Z
- last_edited: 2026-11-25T15:21:43.195Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Skill: Split Long Note" [e553d305-d84c-4efb-8a12-0318fb6d1cd6] 63 lines
--- Databases ---
none
1	# Skill: Split Long Note
2	
3	## Purpose
4	
5	Turn one long note into concept cards. A concept card holds one idea, and its title is a full sentence that states the idea. The learner writes every title. This Skill proposes where to cut, then creates and places the cards.
6	
7	## Input
8	
9	Each request should give:
10	
11	- The long note to split: a card.
12	
13	- The whiteboard where the new cards should go.
14	
15	## Steps
16	
17	### Phase 1: Propose the split
18	
19	1. Read the full [Instructions: Space](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/e199b3b6-7b92-4745-85c1-d98deed41a26) card and follow its rules.
20	
21	2. Read the whole note.
22	
23	3. If no whiteboard was given, look at where the note already sits. If it sits on exactly one whiteboard, propose that one. Otherwise ask.
24	
25	4. Check whether the note is ready. If the ideas inside do not clearly separate yet, say so, explain why in one or two sentences, and stop. Do not force a split.
26	
27	5. Propose the cuts in chat, in Traditional Chinese. For each proposed card, show:
28	
29	   - Which part of the note it covers, by pointing to that part.
30	
31	   - A neutral topic label of a few words, so the learner knows what the piece is about.
32	
33	   Do not write the titles. Do not suggest title wording unless the learner asks.
34	
35	6. Also point out parts that repeat each other, and parts that do not belong to any idea.
36	
37	7. Ask the learner to adjust the cuts and to write one title for each card. Then stop and wait.
38	
39	### Phase 2: Create and place
40	
41	8. Check each title the learner wrote. A title should be a full sentence that states the idea. If a title is only a topic or a term, point it out and ask once whether they want to change it. Accept their decision.
42	
43	9. Create one card for each piece. Use the learner's title exactly as written. The body is the learner's own text from the note, kept word for word, with its formulas, links, citations, and source references.
44	
45	10. Place the cards on the chosen whiteboard near the original note. Propose which cards belong to the same sub-topic, and ask the learner to name each group. Create a section for each group only after the learner gives its name, and use that name exactly as written. Do not name a section yourself.
46	
47	11. Suggest connections between the new cards, each with a short reason. Create a connection only after the learner agrees to it.
48	
49	## Rules
50	
51	- Keep the original long note. Do not edit it, move it, or put it in the trash.
52	
53	- Do not rewrite, shorten, translate, or improve the learner's text in the card bodies.
54	
55	- If a piece of the note has no source reference, do not invent one.
56	
57	- Do not move or restructure other content that is already on the whiteboard.
58	
59	- Do not create any card before the learner has written the titles.
60	
61	## Final report
62	
63	Write in Traditional Chinese. List the cards created, the whiteboard and the sections they are in, the connections created, and any part of the note that was left out of the cards and why.

## Note 14: Skill: Connect Concepts

- id: `67f3e14a-9c8b-48a8-9b41-000e01fb711a`
- created: 2026-11-25T14:56:54.125Z
- last_edited: 2026-11-25T14:56:54.125Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Skill: Connect Concepts" [67f3e14a-9c8b-48a8-9b41-000e01fb711a] 63 lines
--- Databases ---
none
1	# Skill: Connect Concepts
2	
3	## Purpose
4	
5	Find concept cards on different whiteboards that are about the same idea or that depend on each other. Propose connections, and point out duplicates. The goal is to connect concepts across sources, not books to books.
6	
7	## Input
8	
9	Each request should give two or more whiteboards to compare.
10	
11	Optional: one concept to focus on, and the whiteboard where the connections should be drawn.
12	
13	## Steps
14	
15	### Phase 1: Find and propose
16	
17	1. Read the full [Instructions: Space](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/e199b3b6-7b92-4745-85c1-d98deed41a26) card and follow its rules.
18	
19	2. If fewer than two whiteboards were given, ask which ones to compare.
20	
21	3. Read the content of every named whiteboard, and read the cards themselves. Do not match cards by title alone.
22	
23	4. Look for pairs or groups of cards across the whiteboards that fit one of these relations:
24	
25	   - **Same idea:** two cards state the same concept, perhaps in different words.
26	
27	   - **Depends on:** one concept is needed to understand the other.
28	
29	   - **Contrast:** two sources solve the same problem in different ways, or disagree.
30	
31	   - **Example of:** one card is a concrete case of a general idea on another card.
32	
33	5. Report the candidates in chat, in Traditional Chinese. Use a table. For each candidate, show the cards with links, the relation, and a one-sentence reason based on what the cards actually say. Cite the lines that support the reason.
34	
35	6. Put the strongest candidates first. Leave out weak matches that only share a word. If nothing strong is found, say so plainly.
36	
37	7. Ask the learner which candidates they agree with. Then stop and wait.
38	
39	### Phase 2: Connect
40	
41	8. For each candidate the learner agrees with, make the relation visible:
42	
43	   - If both cards are on the same whiteboard, create a connection with a short label for the relation.
44	
45	   - If they are on different whiteboards, ask which whiteboard should show the relation, place the other card there as well, and then create the connection. A card can appear on more than one whiteboard.
46	
47	9. For cards marked as the same idea, only point them out. The learner decides how to merge them and does the merge.
48	
49	## Rules
50	
51	- Do not create any connection or place any card before the learner agrees.
52	
53	- Do not merge, edit, rename, or delete cards.
54	
55	- Do not move or restructure existing content on any whiteboard.
56	
57	- Do not say what a relation means for the learner's own view of the field. Describe the relation between the cards and let the learner judge it.
58	
59	- Separate what the cards say from your own inference.
60	
61	## Final report
62	
63	Write in Traditional Chinese. List the connections created and on which whiteboard, the cards placed on an additional whiteboard, the duplicates left for the learner to merge, and the candidates the learner did not accept.

## Note 15: Skill: Learning Status

- id: `b0b611ec-ba28-47f6-afe1-9c3c7df25eb3`
- created: 2026-11-25T15:07:11.159Z
- last_edited: 2026-11-25T15:07:11.159Z
- whiteboards: unplaced
- change: new since 2026-11-18; full text was not in the prior snapshot

card "Skill: Learning Status" [b0b611ec-ba28-47f6-afe1-9c3c7df25eb3] 71 lines
--- Databases ---
none
1	# Skill: Learning Status
2	
3	## Purpose
4	
5	Look at one topic and say where it stands in the learner's learning workflow, with the evidence, and name the one next step. This Skill only reads. It changes nothing.
6	
7	## Input
8	
9	Each request should give one topic or one whiteboard.
10	
11	If neither is given, ask which topic or whiteboard to check. If the learner is clearly working on one topic in the current conversation, use that one and say so.
12	
13	## The workflow stages
14	
15	1. **Materials:** the source material for the topic is on the whiteboard.
16	
17	2. **Note:** the learner has a long note on the topic in their own words.
18	
19	3. **Review:** the note has been checked against the source.
20	
21	4. **Concept cards:** the note has been split into cards that each hold one idea, with a full-sentence title.
22	
23	5. **Connections:** the concept cards are connected to concept cards from other topics.
24	
25	## Steps
26	
27	1. Read the full [Instructions: Space](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/e199b3b6-7b92-4745-85c1-d98deed41a26) card and follow its rules. Its Learning workflow section is the source for which Skill belongs to which moment.
28	
29	2. Find the whiteboard for the topic. If several whiteboards could match, list them and ask which one.
30	
31	3. Read the whiteboard's content, and read the cards that look like the learner's own notes or concept cards. Do not judge a card from its title alone.
32	
33	4. Decide the status of each stage by walking down this order, and stop at the first stage that is not done:
34	
35	   - No source material on the whiteboard: the next step is to bring the material in.
36	
37	   - Material, but no note in the learner's own words: the next step is to write the note.
38	
39	   - A note whose ideas do not clearly separate yet: the next step is `/review-note`, then keep writing.
40	
41	   - A note whose ideas clearly separate, but no concept cards: the next step is `/split-note`.
42	
43	   - Concept cards here, and concept cards on at least one other topic: the next step is `/connect-concepts`.
44	
45	   - Concept cards here, but no other topic has any: say that this topic is caught up, and that connecting can wait.
46	
47	5. Write the report in chat.
48	
49	## Report format
50	
51	Write the report in Traditional Chinese. Keep technical terms, names, and commands in their original form.
52	
53	- Start with one sentence: the current stage and the next step.
54	
55	- Then a table with one row per stage: the stage, its status (done, in progress, not started, or unsure), and the evidence. The evidence names the real cards, with links.
56	
57	- Then the next step as one command the learner can copy, filled in with the real note, source, or whiteboard when they are known.
58	
59	- Add a small ASCII diagram of the five stages with a marker on the current one.
60	
61	## Rules
62	
63	- Change nothing. Do not create, edit, move, or connect anything, and do not run the next Skill as part of this one.
64	
65	- Name one next step only. Do not list everything that could be done.
66	
67	- Two things cannot be seen from the cards: whether the learner or an AI wrote a card, and whether a note has already been reviewed. When the answer changes the result, ask the learner. Do not guess, and mark the stage as unsure until they answer.
68	
69	- If the topic has no whiteboard or no cards at all, say so plainly and name the first step.
70	
71	- Do not judge the quality of the notes here. That is the job of `/review-note`.

## Note 16: 時間軸導讀：怎麼讀這三列

- id: `d116fe12-0716-4a8c-a437-5505b6b9f5b8`
- created: 2026-11-25T16:21:29.850Z
- last_edited: 2026-11-25T16:23:10.480Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "時間軸導讀：怎麼讀這三列" [d116fe12-0716-4a8c-a437-5505b6b9f5b8] 44 lines
--- Databases ---
none
1	# 時間軸導讀：怎麼讀這三列
2	
3	上面兩個區塊是書單。這裡開始是內容本身：把 1840 年到現在切成十段，同一段時間裡中國和台灣各自發生什麼，並排放在一起。
4	
5	## 結構
6	
7	```
8	         1840  1895  1912  1937  1945  1950  1972  1989  2001  2012
9	中國     | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 |
10	交會     | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 |
11	台灣     | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 | 卡 |
12	```
13	
14	- **中國列與台灣列**：每張卡有一句總結、幾個帶年份的大事、一段「為什麼重要」。
15	
16	- **交會列**：說明那段時間兩邊哪裡互相影響、哪裡各走各的，最後留一個問題給你想。
17	
18	## 建議讀法
19	
20	一欄一欄由左往右讀。每一欄先讀中國卡，再讀台灣卡，最後讀中間的交會卡，試著回答它的問題。
21	
22	時間不多的話，先讀這四欄，它們是兩邊關係轉向的地方：
23	
24	1. **1895-1911**：割讓，兩邊分開。
25	
26	2. **1945-1949**：重新合在一起四年，然後分成兩個政權。
27	
28	3. **1972-1988**：美國換邊，兩邊各自改革。
29	
30	4. **1989-2000**：一邊民主化，一邊鎮壓，制度分岔。
31	
32	## 整條時間軸的一個主軸
33	
34	從 1895 年算起，兩岸由同一個政府實際統治的時間只有 1945 到 1949 年這四年左右。其他時間兩邊各有自己的國家機器、自己的戰爭記憶和自己的現代化路徑。
35	
36	讀的時候可以一直問同一個問題：這！一段，兩邊是被同一件事推著走，還是各走各的？
37	
38	## 限制
39	
40	- 卡片內容是根據我的既有知識寫的，沒有逐條查證出處。年份和數字大致可靠，但引用前請對照書單裡的書。
41	
42	- 最後一欄只寫到 2024 年左右。
43	
44	- 切成十段是為了對齊兩邊，分界點多半遷就政治事件。經濟和社會的變化不會剛好停在這些年份。

## Note 17: 中國 1840-1894：清帝國在外患與內亂中自救

- id: `1c6ffb54-675f-40fa-9665-95e447f38439`
- created: 2026-11-25T16:18:10.584Z
- last_edited: 2026-11-26T01:27:55.376Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1840-1894：清帝國在外患與內亂中自救" [1c6ffb54-675f-40fa-9665-95e447f38439] 23 lines
--- Databases ---
none
1	# 中國 1840-1894：清帝國在外患與內亂中自救
2	
3	<hepta-color type="text" color="yellow">清朝先被英國用砲艦打開通商口岸，接著爆發死亡人數以千萬計的內戰。</hepta-color>朝廷靠地方官員自建的軍隊活了下來，也因此把一部分權力讓給了地方。
4	
5	## 大事
6	
7	- **1840-42 鴉片戰爭**：敗給英國，簽《南京條約》，割讓香港島，開放五個通商口岸。
8	
9	- **1851-64 太平天國**：洪秀全建立的政權佔據江南十多年。這場內戰的死亡人數估計在兩千萬以上。
10	
11	- <hepta-color type="text" color="yellow">**1856-60 第二次鴉片戰爭**</hepta-color><hepta-color type="text" color="yellow">：英法聯軍打進北京。新條約開放更多口岸，台灣的港口也在其中。</hepta-color>
12	
13	- **1861 起 自強運動**：曾國藩、李鴻章辦兵工廠、造船廠與新式海軍。原則是只學技術，不動政治制度。
14	
15	- <hepta-color type="text" color="yellow">**1894 甲午戰爭爆發**</hepta-color><hepta-color type="text" color="yellow">：清朝與日本為了朝鮮開戰。</hepta-color>
16	
17	## 為什麼重要
18	
19	平定太平天國的不是朝廷的正規軍，是湘軍、淮軍這類由地方官員募集、自己籌錢的軍隊。軍權和財權從此留在地方，這是後來軍閥割據的遠因。
20	
21	自強運動做了三十年，日本的明治維新也做了差不多三十年。兩邊的差別在於日本連制度一起改。1894 年的戰爭就是這兩條路的對照實驗。
22	
23	延伸閱讀：茅海建《天朝的崩潰》、孔飛力 *Rebellion and Its Enemies*。

## Note 18: 中國 1895-1911：敗給日本之後，改革追不上革命

- id: `3194a7bd-e0a3-45c0-8963-3fad075aac18`
- created: 2026-11-25T16:18:10.611Z
- last_edited: 2026-11-25T16:18:10.612Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1895-1911：敗給日本之後，改革追不上革命" [3194a7bd-e0a3-45c0-8963-3fad075aac18] 25 lines
--- Databases ---
none
1	# 中國 1895-1911：敗給日本之後，改革追不上革命
2	
3	輸給一向被看成學生的日本，對清朝讀書人的打擊比鴉片戰爭大得多。接下來十六年，朝廷改得越來越快，但每改一步都放出更多反對它的力量。
4	
5	## 大事
6	
7	- **1895 《馬關條約》**：割讓台灣與澎湖，賠款兩億兩白銀。
8	
9	- **1898 戊戌變法**：光緒皇帝採用康有為、梁啟超的主張推動改革，約一百天後被慈禧太后終止。
10	
11	- **1900 義和團與八國聯軍**：朝廷支持排外的民間武力，結果八國軍隊佔領北京。1901 年《辛丑條約》賠款四億五千萬兩。
12	
13	- **1901-11 清末新政**：廢除科舉（1905）、編練新軍、派學生留學、籌備立憲。
14	
15	- **1905 同盟會成立**：孫中山在東京把幾個革命團體合在一起。
16	
17	- **1911 武昌起義**：新軍起事，各省接連宣布獨立。1912 年清帝退位。
18	
19	## 為什麼重要
20	
21	新政其實做了很多事，問題在副作用。科舉是讀書人效忠朝廷的理由，廢掉之後這條線就斷了。新軍和留日學生是朝廷自己培養的，後來成了革命的主力。
22	
23	另一個要記住的點：1895 年之後，「救中國」成為整個世代的核心問題，近代中國民族主義從這裡開始成形。台灣正好在這個起點被割出去。
24	
25	延伸閱讀：羅威廉 *China's Last Empire*、Paine *The Sino-Japanese War of 1894-1895*。

## Note 19: 中國 1912-1936：共和國成立了，但沒有人能統一國家

- id: `4e5eb043-7a00-4f01-841a-e739ea27d05f`
- created: 2026-11-25T16:18:10.635Z
- last_edited: 2026-11-26T01:28:02.654Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1912-1936：共和國成立了，但沒有人能統一國家" [4e5eb043-7a00-4f01-841a-e739ea27d05f] 27 lines
--- Databases ---
none
1	# 中國 1912-1936：共和國成立了，但沒有人能統一國家
2	
3	皇帝沒了，新的中央卻建不起來。這二十多年裡，軍閥、國民黨、共產黨輪流嘗試用武力和組織重建國家，日本則一步步逼近。
4	
5	## 大事
6	
7	- <hepta-color type="text" color="yellow">**1912 中華民國成立**</hepta-color><hepta-color type="text" color="yellow">：袁世凱很快掌握實權。他在 1916 年死後，各省軍人各據一方，稱為軍閥時期。</hepta-color>
8	
9	- <hepta-color type="text" color="yellow">**1919 五四運動**</hepta-color><hepta-color type="text" color="yellow">：學生抗議巴黎和會把德國在山東的權益轉給日本。它同時是一場思想運動，主張白話文、科學與民主。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">**1921 中國共產黨成立**</hepta-color><hepta-color type="text" color="yellow">，</hepta-color><hepta-color type="text" color="yellow">**1924 國共第一次合作**</hepta-color><hepta-color type="text" color="yellow">：兩黨都接受蘇聯的協助與組織方法。</hepta-color>
12	
13	- <hepta-color type="text" color="yellow">**1926-28 北伐**</hepta-color><hepta-color type="text" color="yellow">：國民黨的軍隊由南往北打。1927 年蔣介石清除黨內的共產黨人，兩黨決裂，國民政府定都南京。</hepta-color>
14	
15	- **1931 九一八事變**：日本佔領東北。
16	
17	- **1934-35 長征**：共產黨被國軍圍剿，撤退到陝北。
18	
19	- **1936 西安事變**：張學良扣留蔣介石，逼他停止剿共、一致抗日。
20	
21	## 為什麼重要
22	
23	國民黨在這段時間定型成一個列寧式政黨，也就是由黨來領導政府和軍隊的組織。這套「以黨領政、以黨領軍」的做法，1945 年之後原樣帶到台灣。
24	
25	現代意義的「中國人」認同也是在五四和抗日的氣氛裡成形的。這整段經驗，當時是日本殖民地的台灣沒有參與。
26	
27	延伸閱讀：周策縱《五四運動史》、易勞逸 *The Abortive Revolution*。

## Note 20: 中國 1937-1945：八年抗戰拖垮了國民政府，養大了共產黨

- id: `74c8559b-73b7-4951-85d9-13d9b3708a60`
- created: 2026-11-25T16:18:10.671Z
- last_edited: 2026-11-25T16:18:10.671Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1937-1945：八年抗戰拖垮了國民政府，養大了共產黨" [74c8559b-73b7-4951-85d9-13d9b3708a60] 29 lines
--- Databases ---
none
1	# 中國 1937-1945：八年抗戰拖垮了國民政府，養大了共產黨
2	
3	中國贏了戰爭，成為戰勝國。但打贏的那個政府，財政、軍隊和民心都在這八年裡耗掉了大半。
4	
5	## 大事
6	
7	- **1937 七七事變**：全面戰爭開始。同年 12 月日軍攻陷首都南京，發生南京大屠殺。
8	
9	- **1938 遷都重慶**：國民政府失去沿海最富裕的地區，退到西南內陸。
10	
11	- **1941 珍珠港事件之後**：中國正式成為同盟國的一員。
12	
13	- **1942-44 延安整風**：毛澤東用思想審查和批鬥整肅黨內，確立個人權威。
14	
15	- **1943 《開羅宣言》**：中、美、英三國聲明，戰後台灣與澎湖要歸還中華民國。
16	
17	- **1944 一號作戰**：日軍發動大規模攻勢，國軍損失慘重。
18	
19	- **1945 年 8 月 日本投降**。
20	
21	## 為什麼重要
22	
23	國民政府失去了稅收最多的地區，只能靠印鈔票打仗，造成嚴重的通貨膨脹。軍隊傷亡超過三百萬，最好的部隊在前幾年就打光了。
24	
25	共產黨在日軍後方的農村發展。它的軍隊從 1937 年的幾萬人成長到 1945 年的九十萬人左右。
26	
27	所以 1945 年來接收台灣的，是一個剛打完八年仗、缺錢、缺人、官員紀律很差的政府。
28	
29	延伸閱讀：米德 *China's War with Japan*、高華《紅太陽是怎樣升起的》。

## Note 21: 中國 1945-1949：內戰四年，國民黨失去大陸

- id: `026ce5a7-b994-4a72-8ea4-a00d706aebfb`
- created: 2026-11-25T16:18:10.695Z
- last_edited: 2026-11-26T01:28:15.091Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1945-1949：內戰四年，國民黨失去大陸" [026ce5a7-b994-4a72-8ea4-a00d706aebfb] 27 lines
--- Databases ---
none
1	# 中國 1945-1949：內戰四年，國民黨失去大陸
2	
3	抗戰一結束，國共就開始搶地盤。國民黨起初兵力和裝備都佔優勢，四年後卻只剩下台灣和幾個外島。
4	
5	## <hepta-color type="text" color="yellow">大事</hepta-color>
6	
7	- <hepta-color type="text" color="yellow">**1945 重慶談判**</hepta-color><hepta-color type="text" color="yellow">：蔣介石與毛澤東談了四十多天，沒有解決軍隊和地盤的問題。</hepta-color>
8	
9	- <hepta-color type="text" color="yellow">**1946 全面內戰**</hepta-color><hepta-color type="text" color="yellow">：美國派馬歇爾調停失敗。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">**1947 《中華民國憲法》施行**</hepta-color><hepta-color type="text" color="yellow">：這部在南京制定的憲法，就是台灣今天還在用的那一部。</hepta-color>
12	
13	- <hepta-color type="text" color="yellow">**1948 《動員戡亂時期臨時條款》**</hepta-color><hepta-color type="text" color="yellow">：以內戰為理由凍結憲法的部分條文，擴大總統權力。它後來在台灣用了四十三年。</hepta-color>
14	
15	- <hepta-color type="text" color="yellow">**1948 金圓券改革**</hepta-color><hepta-color type="text" color="yellow">：新貨幣幾個月內崩潰，城市中產階級的積蓄歸零。</hepta-color>
16	
17	- <hepta-color type="text" color="yellow">**1948-49 三大戰役**</hepta-color><hepta-color type="text" color="yellow">：遼瀋、淮海、平津三場決戰，國軍主力被消滅。</hepta-color>
18	
19	- <hepta-color type="text" color="yellow">**1949 年**</hepta-color><hepta-color type="text" color="yellow">** 10 月 1 日 中華人民共和國成立**</hepta-color><hepta-color type="text" color="yellow">。</hepta-color>
20	
21	## 為什麼重要
22	
23	國民黨輸的原因，史學界到現在還在爭。一派強調它自己的貪腐和派系，一派強調抗戰已經把它打空了。兩個原因都是真的，差別在比重。
24	
25	對台灣最直接的後果有兩個。第一，憲法和臨時條款這套為全中國設計、又被內戰凍結的制度，整套搬到了台灣。第二，內戰從來沒有簽過停戰協定。在法律上，這場仗到今天都沒有正式結束。
26	
27	延伸閱讀：文安立 *Decisive Encounters*、易勞逸 *Seeds of Destruction*。

## Note 22: 中國 1950-1971：新國家用一場接一場的運動改造社會

- id: `10b3905e-7f1e-4820-b079-552555d97483`
- created: 2026-11-25T16:18:10.716Z
- last_edited: 2026-11-26T01:28:19.534Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1950-1971：新國家用一場接一場的運動改造社會" [10b3905e-7f1e-4820-b079-552555d97483] 29 lines
--- Databases ---
none
1	# 中國 1950-1971：新國家用一場接一場的運動改造社會
2	
3	共產黨建立了中國近百年來控制力最強的政府，然後用這個控制力推動了兩場大災難。
4	
5	## 大事
6	
7	- **1950 參加韓戰**：中國軍隊進入朝鮮半島和美軍作戰。原本準備好的攻台計畫因此擱置。
8	
9	- **1950-53 土地改革與鎮壓反革命**：地主階級被消滅，黨的組織一路伸進每個村子。
10	
11	- **1957 反右運動**：幾十萬名批評過黨的知識分子被打成「右派」。
12	
13	- **1958-62 大躍進與大饑荒**：強迫農村合併成人民公社、全民煉鋼，加上地方虛報產量，造成數千萬人餓死。
14	
15	- <hepta-color type="text" color="yellow">**1960 前後 中蘇分裂**</hepta-color><hepta-color type="text" color="yellow">：中國和蘇聯從盟友變成敵人。</hepta-color>
16	
17	- **1964 第一顆原子彈試爆成功**。
18	
19	- **1966 文化大革命開始**：毛澤東發動學生和群眾攻擊黨和政府裡的幹部。
20	
21	- **1971 取得聯合國的中國席位**。
22	
23	## 為什麼重要
24	
25	饑荒的機制值得弄懂：上面定了不可能的目標，下面不敢說真話，只好虛報。中央照著假數字徵糧，農村就沒有東西吃。這是資訊只能往上報好消息的體制會出的事。
26	
27	這段經驗留給今天的黨兩個很深的習慣：害怕失控的群眾運動，以及不允許公開檢討自己的歷史。
28	
29	延伸閱讀：魏昂德 *China Under Mao*、楊繼繩《墓碑》。

## Note 23: 中國 1972-1988：先和美國和解，再改革開放

- id: `0a0c0e2f-3b70-4530-905d-aeb1bf9cc01c`
- created: 2026-11-25T16:18:10.741Z
- last_edited: 2026-11-26T01:28:22.672Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1972-1988：先和美國和解，再改革開放" [0a0c0e2f-3b70-4530-905d-aeb1bf9cc01c] 25 lines
--- Databases ---
none
1	# 中國 1972-1988：先和美國和解，再改革開放
2	
3	為了對抗蘇聯，毛澤東轉向美國。他死後，鄧小平把國家的重心從階級鬥爭換成經濟建設。
4	
5	## 大事
6	
7	- **1972 尼克森訪問中國**：兩國發表《上海公報》。美國在公報裡說它「認知」海峽兩岸的中國人都認為只有一個中國。
8	
9	- **1976 毛澤東去世**：文革結束，「四人幫」被捕。
10	
11	- **1978 十一屆三中全會**：黨決定把工作重心轉到經濟上。農村開始把土地包給各家各戶耕種。
12	
13	- <hepta-color type="text" color="yellow">**1979 美中建交**</hepta-color><hepta-color type="text" color="yellow">：同一天，北京發表《告台灣同胞書》，停止對金門的砲擊，對台政策從「解放台灣」改成「和平統一」。</hepta-color>
14	
15	- **1980 深圳經濟特區**：劃出一塊地方試驗市場經濟和外資。
16	
17	- **1981 「葉九條」**，之後發展成 **「一國兩制」**：統一後台灣可以保留原有制度。這套辦法 1984 年先用在香港的談判上。
18	
19	## 為什麼重要
20	
21	改革的做法是先在小範圍試，成功了再推廣。農村包產到戶和經濟特區都是這樣來的。這和毛時代由上而下一次全面推行，是相反的方法。
22	
23	要注意鄧小平只開放經濟。1979 年他就提出「四項基本原則」，劃定黨的領導不能挑戰。1989 年的結局在這裡已經埋下。
24	
25	延伸閱讀：傅高義《鄧小平改變中國》、Gewirtz *Never Turn Back*。

## Note 24: 中國 1989-2000：六四之後，只開放經濟，不開放政治

- id: `071fa5dc-70c8-496d-b9da-de85f884d5a1`
- created: 2026-11-25T16:18:10.757Z
- last_edited: 2026-11-26T01:28:32.303Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 1989-2000：六四之後，只開放經濟，不開放政治" [071fa5dc-70c8-496d-b9da-de85f884d5a1] 23 lines
--- Databases ---
none
1	# 中國 1989-2000：六四之後，只開放經濟，不開放政治
2	
3	1989 年黨用軍隊結束了抗議。之後它和人民之間形成一個沒有明說的交換：黨讓你有機會過好日子，你不要碰政治。
4	
5	## 大事
6	
7	- <hepta-color type="text" color="yellow">**1989 六四事件**</hepta-color><hepta-color type="text" color="yellow">：學生和市民在天安門廣場抗議了近兩個月，要求政治改革和懲治貪腐。6 月 3 日到 4 日，軍隊開進北京鎮壓。主張對話的總書記趙紫陽下台。</hepta-color>
8	
9	- **1991 蘇聯解體**：中共把它當成反面教材仔細研究。
10	
11	- **1992 鄧小平南巡**：他到南方各地講話，壓過黨內保守派，確定繼續走市場經濟的路。
12	
13	- **1995-96 台海飛彈危機**：為了反對李登輝訪美和台灣的總統直選，解放軍向台灣附近海域發射飛彈。美國派出兩個航空母艦戰鬥群。
14	
15	- **1997 香港移交**，**1999 澳門移交**：「一國兩制」開始實際運作。
16	
17	## 為什麼重要
18	
19	黨從 1989 年和蘇聯解體得到的結論是：<hepta-color type="text" color="yellow">政治上放鬆會亡黨。所以它加強愛國主義教育，把「百年屈辱」的歷史敘事放到學校課程的中心。</hepta-color>台灣在這套敘事裡的位置，是屈辱還沒有洗清的最後一塊。
20	
21	1996 年的危機則讓解放軍看到自己和美軍的差距。此後二十多年的軍事現代化，很大一部分是針對這個差距設計的。
22	
23	延伸閱讀：趙紫陽《國家的囚徒》、馬利德 *The Party*。

## Note 25: 中國 2001-2012：加入世界貿易組織，成為世界工廠

- id: `0ffff891-6075-48f1-bd2e-88be808e12d8`
- created: 2026-11-25T16:18:10.775Z
- last_edited: 2026-11-26T01:29:04.863Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 2001-2012：加入世界貿易組織，成為世界工廠" [0ffff891-6075-48f1-bd2e-88be808e12d8] 25 lines
--- Databases ---
none
1	# 中國 2001-2012：加入世界貿易組織，成為世界工廠
2	
3	<hepta-color type="text" color="yellow">這十年是中國成長最快的一段。它的經濟規模從世界第六升到第二，和各國的力量對比也跟著改變。</hepta-color>
4	
5	## 大事
6	
7	- **2001 加入世界貿易組織（WTO）**：關稅降低，外資和訂單大量湧入，出口連年高速成長。
8	
9	- <hepta-color type="text" color="yellow">**2002 胡錦濤接任總書記**</hepta-color><hepta-color type="text" color="yellow">：這個時期的最高層是九個人分工的集體領導。</hepta-color>
10	
11	- **2005 《反分裂國家法》**：第八條寫明，在三種情況下可以用「非和平方式」處理台灣問題。
12	
13	- <hepta-color type="text" color="yellow">**2008 北京奧運**</hepta-color><hepta-color type="text" color="yellow">，同年全球金融危機：中國推出大規模刺激方案，相對受傷較輕。</hepta-color>
14	
15	- <hepta-color type="text" color="yellow">**2010 國內生產總值超過日本**</hepta-color><hepta-color type="text" color="yellow">，成為世界第二大經濟體。</hepta-color>
16	
17	- <hepta-color type="text" color="yellow">**2012 習近平接任總書記**</hepta-color><hepta-color type="text" color="yellow">。</hepta-color>
18	
19	## 為什麼重要
20	
21	這段時間北京對台灣的做法以經濟為主：開放市場、讓利、吸引台商。背後的想法是經濟整合久了，政治上自然會靠近。
22	
23	同時有兩件事在累積。一是貪腐和地方債務隨著成長擴大。<hepta-color type="text" color="yellow">二是金融危機讓不少中國菁英認為西方模式在走下坡</hepta-color>。這兩件事是下一個時期轉向的背景。
24	
25	延伸閱讀：諾頓 *The Chinese Economy*、吳介民《尋租中國》。

## Note 26: 中國 2012 之後：習近平集中權力，對內對外都轉硬

- id: `9166ee55-53b2-43dc-aa0d-d31f389dbf03`
- created: 2026-11-25T16:18:10.792Z
- last_edited: 2026-11-25T16:18:10.792Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中國 2012 之後：習近平集中權力，對內對外都轉硬" [9166ee55-53b2-43dc-aa0d-d31f389dbf03] 29 lines
--- Databases ---
none
1	# 中國 2012 之後：習近平集中權力，對內對外都轉硬
2	
3	習近平上台後，把分散在集體領導裡的權力收回到自己手上，也把黨的控制重新伸進企業、媒體和社會。
4	
5	## 大事
6	
7	- **2012-13 習近平接任**：以反貪腐運動整肅了大批高官和將領。
8	
9	- **2013 「一帶一路」**：用貸款和基礎建設擴大對外影響力。
10	
11	- **2015 前後 南海造島**：在有主權爭議的島礁上填海，修建跑道和軍事設施。
12	
13	- **2018 修改憲法**：取消國家主席連任兩屆的限制。
14	
15	- **2019 年 1 月 對台講話**：習近平提出要探索「一國兩制台灣方案」，並重申不承諾放棄使用武力。
16	
17	- **2019-20 香港**：反對《逃犯條例》修訂的大規模抗議之後，北京在 2020 年直接為香港制定國家安全法。
18	
19	- **2022 第三個任期**：同年 8 月美國眾議院議長裴洛西訪問台灣，解放軍在台灣周圍舉行大規模演習。此後軍機越過海峽中線成為常態。
20	
21	## 為什麼重要
22	
23	習近平把「統一」和「中華民族偉大復興」綁在一起，等於把台灣問題寫進他自己的政績目標裡。
24	
25	香港的變化對台灣影響很大。「一國兩制」本來是設計給台灣看的示範，2020 年之後這個示範在台灣失去了說服力。
26	
27	這張卡的內容大約到 2024 年為止。更近的發展要自己查新聞補上。
28	
29	延伸閱讀：謝淑麗 *Overreach*、賽奇 *From Rebel to Ruler*。

## Note 27: 交會 1840-1894：台灣是清帝國最晚才認真經營的邊疆

- id: `f500b5ff-c43b-4ca0-bd16-d825900f6974`
- created: 2026-11-25T16:20:34.657Z
- last_edited: 2026-11-26T01:39:56.584Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1840-1894：台灣是清帝國最晚才認真經營的邊疆" [f500b5ff-c43b-4ca0-bd16-d825900f6974] 17 lines
--- Databases ---
none
1	# 交會 1840-1894：台灣是清帝國最晚才認真經營的邊疆
2	
3	<hepta-color type="text" color="yellow">這段時間兩邊是同一個國家，但台灣在帝國裡的位置很邊緣。</hepta-color>
4	
5	**連動的地方**
6	
7	- 第二次鴉片戰爭的條約，直接造成台灣開港。台灣的茶和樟腦從此接上世界市場。
8	
9	- 自強運動的重心在沿海和長江。台灣要等到被日本和法國打過，才得到建省和近代化建設。
10	
11	**不同步的地方**
12	
13	太平天國打掉了江南的半條命，台灣幾乎沒有被波及。這段時間台灣自己的大事是開港後的貿易成長和漢人往山區擴張。
14	
15	**想一想**
16	
17	<hepta-color type="text" color="yellow">清朝統治台灣兩百多年，其中只有最後二十年是積極經營。這件事對「台灣自古屬於中國」這句話有什麼影響？</hepta-color>

## Note 28: 交會 1895-1911：一紙條約把兩邊分開，各自走上不同的現代化

- id: `33f3abc5-074c-46ab-9c89-490f5837c969`
- created: 2026-11-25T16:20:34.679Z
- last_edited: 2026-11-26T01:40:33.012Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1895-1911：一紙條約把兩邊分開，各自走上不同的現代化" [33f3abc5-074c-46ab-9c89-490f5837c969] 17 lines
--- Databases ---
none
1	# 交會 1895-1911：一紙條約把兩邊分開，各自走上不同的現代化
2	
3	1895 年是第一個交會點。在這之後的五十年，兩邊不在同一個國家裡。
4	
5	**連動的地方**
6	
7	- 《馬關條約》是在日本下關談的，談的人是李鴻章和伊藤博文。台灣人沒有參與，事後才知道。
8	
9	- 同一場戰敗，在中國催生了改革和革命，在台灣則開始了殖民統治。
10	
11	**不同步的地方**
12	
13	<hepta-color type="text" color="yellow">中國的現代化是自己摸索的：變法、新政、革命，方向一直在吵。台灣的現代化是外來政權由上而下裝上去的，效率高，但台灣人沒有決定權。</hepta-color>
14	
15	**想一想**
16	
17	1905 年中國廢除科舉，同一年台灣總督府財政獨立。這兩件事各自說明了兩地的國家機器處在什麼狀態？

## Note 29: 交會 1912-1936：兩邊同時在問「我們是誰」，答案沒有對上

- id: `2a80c85f-93f3-4570-9311-d258d79a8985`
- created: 2026-11-25T16:20:34.706Z
- last_edited: 2026-11-26T01:40:58.956Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1912-1936：兩邊同時在問「我們是誰」，答案沒有對上" [2a80c85f-93f3-4570-9311-d258d79a8985] 19 lines
--- Databases ---
none
1	# 交會 1912-1936：兩邊同時在問「我們是誰」，答案沒有對上
2	
3	這是兩邊距離最遠的一段。中華民國成立時，台灣已經是日本領土十七年了。
4	
5	**連動的地方**
6	
7	- 五四運動的白話文和新思想傳到台灣，台灣的新文學運動受它影響。
8	
9	- 一些台灣青年到中國讀書或參加革命，在那裡他們常被叫做「台灣籍民」，身分是日本臣民。
10	
11	**不同步的地方**
12	
13	中國民族主義在五四和抗日裡成形時，針對的敵人是日本。同一時間，台灣人是在日本統治下、用日本的法律和議會請願來爭取權利。兩邊形成政治認同的經驗完全不同。
14	
15	<hepta-color type="text" color="yellow">還有一個常被忽略的事實：中國共產黨和國民黨在 1930 年代都曾把台灣和朝鮮並列，看成應該脫離日本獨立的弱小民族。「收復台灣」是 1940 年代初才成為明確主張的。</hepta-color>
16	
17	**想一想**
18	
19	<hepta-color type="text" color="yellow">如果一群人沒有一起經歷過建立認同的關鍵事件，後來要怎麼說他們屬於同一個民族？</hepta-color>

## Note 30: 交會 1937-1945：同一場戰爭，兩邊站在對立的陣營

- id: `f3cca08a-e215-40a1-8b19-04b3c2dfcf6e`
- created: 2026-11-25T16:20:34.726Z
- last_edited: 2026-11-26T01:41:10.381Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1937-1945：同一場戰爭，兩邊站在對立的陣營" [f3cca08a-e215-40a1-8b19-04b3c2dfcf6e] 19 lines
--- Databases ---
none
1	# 交會 1937-1945：同一場戰爭，兩邊站在對立的陣營
2	
3	中國人和台灣人在這場戰爭裡，法律上是敵國的國民。
4	
5	**連動的地方**
6	
7	- 台灣是日軍南進和轟炸中國的基地。從台灣起飛的飛機轟炸過中國的城市。
8	
9	- 1943 年的《開羅宣言》決定了台灣戰後的去向。和 1895 年一樣，台灣人沒有參與這個決定。
10	
11	**不同步的地方**
12	
13	<hepta-color type="text" color="yellow">中國的戰爭記憶是被侵略、逃難和屠殺。台灣的戰爭記憶是被動員、被美軍轟炸和物資配給。</hepta-color>
14	
15	要小心《開羅宣言》的性質。它是三國領袖的戰時聲明，表達的是打算怎麼做。領土的正式轉移在國際法上要靠和約。這就是為什麼 1951 年的《舊金山和約》那麼重要。
16	
17	**想一想**
18	
19	1945 年在台北街頭歡迎國軍的台灣人，和下船的國軍士兵，各自以為對方是什麼樣的人？

## Note 31: 交會 1945-1949：兩邊重新合在一起四年，然後分成兩個政權

- id: `a63ab4e1-33cf-4b6e-ae82-59ff3a133fc1`
- created: 2026-11-25T16:20:34.741Z
- last_edited: 2026-11-26T01:42:31.184Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1945-1949：兩邊重新合在一起四年，然後分成兩個政權" [a63ab4e1-33cf-4b6e-ae82-59ff3a133fc1] 19 lines
--- Databases ---
none
1	# 交會 1945-1949：兩邊重新合在一起四年，然後分成兩個政權
2	
3	這是第二個交會點，也是今天整個問題的起點。
4	
5	**連動的地方**
6	
7	- 中國的內戰直接決定台灣的命運。台灣的米和糖被運去支援戰場，中國的通貨膨脹也傳進台灣。
8	
9	- 二二八時派來鎮壓的部隊，是從內戰的兵力裡抽調出來的。
10	
11	- 國民黨在中國輸掉內戰，所以整個中央政府搬到台灣。
12	
13	<hepta-color type="text" color="yellow">**不同步的地方**</hepta-color>
14	
15	<hepta-color type="text" color="yellow">1949 年之後出現一個奇特的局面：兩個政府都說自己是全中國唯一合法的政府，也都說台灣是中國的一部分。兩邊爭的是誰代表中國，沒有人問台灣人想不想當中國的一部分。</hepta-color>
16	
17	**想一想**
18	
19	兩岸實際上由同一個政府有效統治的時間，從 1945 年 10 月到 1949 年 12 月，大約四年。把這個數字和「分離了一百三十年」放在一起看，你會怎麼描述兩岸的關係？

## Note 32: 交會 1950-1971：冷戰把分裂凍結起來

- id: `77112038-e0c4-4e78-b2b4-7704fcca44b7`
- created: 2026-11-25T16:20:34.755Z
- last_edited: 2026-11-25T16:20:34.755Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1950-1971：冷戰把分裂凍結起來" [77112038-e0c4-4e78-b2b4-7704fcca44b7] 21 lines
--- Databases ---
none
1	# 交會 1950-1971：冷戰把分裂凍結起來
2	
3	這是第三個交會點的前半段。兩岸的分界本來可能在 1950 年就被打破，是韓戰改變了這件事。
4	
5	**連動的地方**
6	
7	- 1950 年初美國已經表示不介入台灣。韓戰爆發後，美國把台灣看成圍堵共產勢力的一環，才派艦隊進入海峽。
8	
9	- 1954 和 1958 年的兩次砲戰，雙方都在試探美國的底線。結果是美國協防台灣，但不支持國民黨反攻大陸。
10	
11	- 1971 年聯合國大會第 2758 號決議把中國席位交給北京。決議處理的是「誰代表中國」，文字裡沒有提到台灣的地位。
12	
13	**不同步的地方**
14	
15	中國在這二十年經歷大饑荒和文革，台灣則是土地改革和出口工業。兩邊的生活水準和社會結構在這時拉開很大的差距。
16	
17	兩邊也有相似之處：都是一黨專政，都有領袖崇拜，都用政治案件整肅異己。規模和手段差很多，但體制的型態是同一類。
18	
19	**想一想**
20	
21	如果韓戰沒有爆發，1950 年的台灣最可能發生什麼事？

## Note 33: 交會 1972-1988：美國換邊，兩岸各自開始改革

- id: `08740f30-ce75-42b3-b0ea-21b09109e17b`
- created: 2026-11-25T16:20:34.772Z
- last_edited: 2026-11-25T16:20:34.772Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1972-1988：美國換邊，兩岸各自開始改革" [08740f30-ce75-42b3-b0ea-21b09109e17b] 21 lines
--- Databases ---
none
1	# 交會 1972-1988：美國換邊，兩岸各自開始改革
2	
3	這是第三個交會點的後半段。同一個外部變化，把兩邊都推上了改革的路。
4	
5	**連動的地方**
6	
7	- 美國為了聯合中國對抗蘇聯，在 1979 年改為承認北京。但美國國會同年通過《台灣關係法》，保留了對台灣的安全承諾。美國的「戰略模糊」就是從這個組合來的：不說一定會出兵，也不說一定不會。
8	
9	- 北京在建交當天改變對台政策，從武力解放改成和平統一加上一國兩制。
10	
11	- 台灣失去外交承認後，政權必須向內尋找支持，本土化和民主化因此加速。
12	
13	**不同步的地方**
14	
15	兩邊都在 1978 到 1988 年之間轉向，但方向不一樣。中國改的是經濟，政治不動。台灣的經濟早已起飛，這十年改的是政治。
16	
17	1987 年有一個巧合值得記住：台灣解嚴、開放探親，同一年台積電成立。政治開放、兩岸重新接觸、半導體產業，這三條線在同一年起步。
18	
19	**想一想**
20	
21	美國到今天都沒有說過「台灣是中國的一部分」。它在《上海公報》裡用的動詞是什麼？這個用詞留下了什麼空間？

## Note 34: 交會 1989-2000：一邊走向民主，一邊鎮壓民主，兩邊的制度從此分岔

- id: `e178e03f-f17e-46e0-a96e-971e5604a19b`
- created: 2026-11-25T16:20:34.787Z
- last_edited: 2026-11-26T01:43:31.108Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 1989-2000：一邊走向民主，一邊鎮壓民主，兩邊的制度從此分岔" [e178e03f-f17e-46e0-a96e-971e5604a19b] 19 lines
--- Databases ---
none
1	# 交會 1989-2000：一邊走向民主，一邊鎮壓民主，兩邊的制度從此分岔
2	
3	這是第四個交會點的開始。1989 到 1990 年，兩邊的學生都走上了廣場，結局相反。
4	
5	<hepta-color type="text" color="yellow">**連動的地方**</hepta-color>
6	
7	- <hepta-color type="text" color="yellow">天安門的鎮壓在台灣電視上播出。隔年台灣的學生在中正紀念堂靜坐，政府選擇了對話。</hepta-color>
8	
9	- <hepta-color type="text" color="yellow">台灣在 1991 年單方面宣布內戰狀態結束，之後兩岸才有 1992 年和 1993 年的會談。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">台灣的民主化讓北京不安，因為直接選舉會產生一個只對台灣選民負責的政府。1995 到 1996 年的飛彈就是針對這件事。結果適得其反，李登輝的得票反而增加。</hepta-color>
12	
13	**不同步的地方**
14	
15	在此之前，兩邊都是一黨統治，爭的是誰代表中國。在此之後，兩邊的差別變成制度的差別<hepta-color type="text" color="yellow">。「統一」對台灣人的意思也跟著變了：它代表要接受一個自己沒有投票權的政府。</hepta-color>
16	
17	**想一想**
18	
19	北京過去的對手是國民黨，可以用黨對黨的方式談。當台灣的政府是選出來的，而且每四年可能換人，北京原本的做法會遇到什麼困難？

## Note 35: 交會 2001-2012：經濟整合到最高點，政治距離沒有縮短

- id: `146ffc69-9700-44a9-8809-5fa059e6afe9`
- created: 2026-11-25T16:20:34.805Z
- last_edited: 2026-11-26T01:43:40.818Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 2001-2012：經濟整合到最高點，政治距離沒有縮短" [146ffc69-9700-44a9-8809-5fa059e6afe9] 21 lines
--- Databases ---
none
1	# 交會 2001-2012：經濟整合到最高點，政治距離沒有縮短
2	
3	兩邊幾乎同時加入世界貿易組織。之後十年，台灣的資金和技術成為中國出口經濟的重要零件。
4	
5	<hepta-color type="text" color="yellow">**連動的地方**</hepta-color>
6	
7	- <hepta-color type="text" color="yellow">台商在中國設廠，高峰期有上百萬台灣人在中國工作和生活。中國沿海的電子業供應鏈，很大一部分是台灣企業帶過去的。</hepta-color>
8	
9	- <hepta-color type="text" color="yellow">北京的策略是「以經促統」，用經濟利益換政治上的靠近。2005 年同時做了兩件事：通過《反分裂國家法》，以及接待國民黨主席。一手硬，一手軟。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">2008 年之後兩岸簽了二十多項協議，包含直航和 ECFA。</hepta-color>
12	
13	**不同步的地方**
14	
15	經濟往來最密切的這幾年，台灣人的認同並沒有往中國靠近。政治大學的調查裡，自認只是「台灣人」的比例在 2008 年之後繼續上升，並且超過了一半。
16	
17	這是一個重要的反例。它說明經濟整合不會自動帶來政治認同，接觸變多有時反而讓人更清楚彼此的不同。
18	
19	**想一想**
20	
21	用你熟悉的系統來比喻：兩個服務之間的流量很大、耦合很深，這代表它們應該合併成一個服務嗎？決定合不合併的是什麼？

## Note 36: 交會 2012 之後：和平統一的說服力下降，軍事壓力上升

- id: `c3b19967-85bb-459e-b54b-220361ffcfad`
- created: 2026-11-25T16:20:34.820Z
- last_edited: 2026-11-26T01:43:57.359Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "交會 2012 之後：和平統一的說服力下降，軍事壓力上升" [c3b19967-85bb-459e-b54b-220361ffcfad] 28 lines
--- Databases ---
none
1	# 交會 2012 之後：和平統一的說服力下降，軍事壓力上升
2	
3	這是第四個交會點現在的樣子。兩邊的實力差距變大，心理距離也變大。
4	
5	**連動的地方**
6	
7	- 2014 年的太陽花運動讓「以經促統」在台灣踩了煞車。
8	
9	- <hepta-color type="text" color="yellow">2019 到 2020 年香港的變化，讓「一國兩制」在台灣幾乎沒有支持者。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">2016 年之後北京切斷官方溝通，改用軍機、軍艦、挖走邦交國和限制貿易來施壓。</hepta-color>
12	
13	- <hepta-color type="text" color="yellow">美中競爭升高後，台灣的晶片產業成為兩強都在意的資源。</hepta-color>
14	
15	**哪些東西幾十年沒變，哪些變得很快**
16	
17	| 幾乎沒變 | 變得很快 |
18	| --- | --- |
19	| 北京主張台灣是中國的一部分 | 兩岸的軍力對比 |
20	| 美國的戰略模糊 | 台灣人的認同 |
21	| 1951 年和約留下的地位問題 | 台灣在供應鏈裡的位置 |
22	| 多數台灣人選擇維持現狀 | 北京領導人的個人權力 |
23	
24	讀新聞時先分辨它講的是左邊還是右邊。左邊的東西動了才是大事。
25	
26	**想一想**
27	
28	「維持現狀」需要三方都覺得改變現狀的代價比忍受現狀高。上面右邊那一欄的四項變化，各自是在提高還是降低哪一方的代價？

## Note 37: 台灣 1840-1894：清朝的邊疆被捲進國際競爭

- id: `56334a36-dc49-47a3-b0fd-5055f220968e`
- created: 2026-11-25T16:19:34.177Z
- last_edited: 2026-11-25T16:19:34.177Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1840-1894：清朝的邊疆被捲進國際競爭" [56334a36-dc49-47a3-b0fd-5055f220968e] 23 lines
--- Databases ---
none
1	# 台灣 1840-1894：清朝的邊疆被捲進國際競爭
2	
3	清朝統治台灣的前一百多年，態度是消極的：限制移民、不讓漢人進山、盡量少花錢。這個態度到 1870 年代才被外力逼著改變。
4	
5	## 大事
6	
7	- **1860 前後 開港**：第二次鴉片戰爭後的條約開放淡水、安平，之後加上雞籠（基隆）和打狗（高雄）。茶、糖、樟腦開始大量出口，北部的經濟地位超過南部。
8	
9	- **1874 牡丹社事件**：日本以琉球船民被原住民殺害為理由，出兵恆春半島。這是日本第一次對外用兵。
10	
11	- **1875 起 沈葆楨的新政策**：解除渡台禁令，推動「開山撫番」，也就是開路進入山區、把原住民地區納入統治。
12	
13	- **1884-85 清法戰爭**：法軍攻打基隆、淡水，封鎖台灣，佔領澎湖。
14	
15	- **1885 台灣建省**：劉銘傳擔任第一任巡撫，蓋鐵路、架電報線、重新丈量土地來增加稅收。
16	
17	## 為什麼重要
18	
19	清朝是在日本和法國都打過台灣之後，才認定這座島在國防上很重要。台灣當一個省只有十年。
20	
21	同一段時間，島上的漢人社會也在變。早期移民用祖籍分群，漳州人、泉州人、客家人之間常常械鬥。到十九世紀後半，越來越多人改用自己在台灣住的地方來認同。這個變化叫「土著化」，學界對它的程度有爭論。
22	
23	延伸閱讀：邵式柏《臺灣邊疆的治理與政治經濟》、柯志明《番頭家》。

## Note 38: 台灣 1895-1911：日本用軍隊和警察建立殖民統治

- id: `b3305fb2-4508-455e-9437-5a667e427fda`
- created: 2026-11-25T16:19:34.202Z
- last_edited: 2026-11-26T01:27:33.243Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1895-1911：日本用軍隊和警察建立殖民統治" [b3305fb2-4508-455e-9437-5a667e427fda] 25 lines
--- Databases ---
none
1	# 台灣 1895-1911：日本用軍隊和警察建立殖民統治
2	
3	台灣成為日本的第一個殖民地。前幾年是戰爭和鎮壓，之後日本用調查、警察和基礎建設把這座島變成一個管得到每一戶的地方。
4	
5	## 大事
6	
7	- **1895 台灣民主國與乙未戰爭**：官員和仕紳在割讓後宣布成立「台灣民主國」，想引來外國干涉。日軍 5 月底登陸，10 月攻下台南。各地民間武力的抵抗比官方軍隊激烈，死亡人數以萬計。
8	
9	- **1896 「六三法」**：日<hepta-color type="text" color="yellow">本國會授權台灣總督可以自己發布和法律同等效力的命令。台灣因此和日本本土適用不同的法律。</hepta-color>
10	
11	- **1898 起 後藤新平的治理**：他是總督府的民政長官。做法是先做土地、戶口和舊習慣的全面調查，再用警察加上保甲（鄰里互相擔保、連帶負責的制度）來控制地方。
12	
13	- **1900 台灣製糖株式會社成立**：日本資本的新式糖廠開始取代舊式糖廍。
14	
15	- **1905 財政獨立**：台灣總督府不再需要東京的補助。
16	
17	- **1908 縱貫鐵路全線通車**：基隆到高雄連成一線。
18	
19	## 為什麼重要
20	
21	這是台灣第一次被一個現代國家徹底管理。土地有圖、每個人有戶籍、全島有統一的度量衡和貨幣。
22	
23	要同時看到兩面。<hepta-color type="text" color="yellow">這些建設是真的，而它們的目的是讓殖民地能賺錢、好管理。武裝抵抗一直持續到 1902 年前後才被壓下去，法律上台灣人也始終是次一等的臣民。</hepta-color>
24	
25	延伸閱讀：矢內原忠雄《帝國主義下的臺灣》、周婉窈《臺灣歷史圖說》。

## Note 39: 台灣 1912-1936：從武裝抵抗轉向政治運動，「台灣人」的意識出現

- id: `62aa7751-ccda-44e3-8d41-a2f3ef1db754`
- created: 2026-11-25T16:19:34.228Z
- last_edited: 2026-11-26T01:30:11.303Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1912-1936：從武裝抵抗轉向政治運動，「台灣人」的意識出現" [62aa7751-ccda-44e3-8d41-a2f3ef1db754] 25 lines
--- Databases ---
none
1	# 台灣 1912-1936：從武裝抵抗轉向政治運動，「台灣人」的意識出現
2	
3	<hepta-color type="text" color="yellow">新一代台灣人受的是日本教育，他們改用演講、報紙、請願和組黨來爭取權利。</hepta-color>在這個過程裡，「台灣人」第一次成為一個政治上的自稱。
4	
5	## 大事
6	
7	- **1915 噍吧哖事件（西來庵事件）**：最後一次大規模的漢人武裝起事，被處死和戰死的人數以千計。
8	
9	- <hepta-color type="text" color="yellow">**1919 第一位文官總督上任**</hepta-color><hepta-color type="text" color="yellow">：日本改採「內地延長主義」，主張逐步把台灣和日本本土一樣對待。</hepta-color>
10	
11	- **1921 台灣文化協會成立**：林獻堂、蔣渭水等人用演講和讀報社做大眾啟蒙。同年開始「台灣議會設置請願運動」，到 1934 年一共向東京請願十五次，要求設立民選的台灣議會。
12	
13	- **1927 文化協會分裂，台灣民眾黨成立**：這是台灣人組成的第一個合法政黨。1928 年台灣共產黨在上海成立。
14	
15	- **1930 霧社事件**：賽德克族人起事反抗，日本出動軍隊和飛機鎮壓。同年嘉南大圳完工。
16	
17	- **1935 第一次地方選舉**：只選一半的議員，而且只有繳稅達一定金額的男性能投票。
18	
19	## 為什麼重要
20	
21	請願運動的主張是：台灣有自己的歷史和特殊情況，所以應該有自己的議會。這個論點預設了「台灣是一個單位」。
22	
23	運動者對自己是誰並沒有共識。有人把希望放在中國，有人想在日本帝國內爭取自治，有人主張階級革命。這些分歧在 1945 年之後還會再出現。
24	
25	延伸閱讀：吳叡人《福爾摩沙意識形態》、陳翠蓮《臺灣人的抵抗與認同》。

## Note 40: 台灣 1937-1945：台灣人被動員去打日本的戰爭

- id: `191e03a5-be46-4c9c-bedf-3522d4d7c05e`
- created: 2026-11-25T16:19:34.245Z
- last_edited: 2026-11-26T01:31:22.005Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1937-1945：台灣人被動員去打日本的戰爭" [191e03a5-be46-4c9c-bedf-3522d4d7c05e] 25 lines
--- Databases ---
none
1	# 台灣 1937-1945：台灣人被動員去打日本的戰爭
2	
3	<hepta-color type="text" color="yellow">日本和中國開戰後，台灣從殖民地變成戰爭的後方基地。總督府要台灣人在語言、信仰和忠誠上都變成日本人。</hepta-color>
4	
5	## 大事
6	
7	- **1936-37 皇民化運動開始**：政策的三個口號是皇民化、工業化、南進基地化。報紙的漢文欄被取消，推行說日語、參拜神社。
8	
9	- **1940 改姓名**：鼓勵台灣人改用日本式姓名。
10	
11	- <hepta-color type="text" color="yellow">**1942 陸軍特別志願兵**</hepta-color><hepta-color type="text" color="yellow">：台灣人開始以士兵身分進入日本軍隊。原住民青年被編成「高砂義勇隊」送往南洋。</hepta-color>
12	
13	- **1944-45 美軍空襲**：1945 年 5 月 31 日的台北大空襲造成數千人死傷。
14	
15	- **1945 年初 全面徵兵**。
16	
17	- **1945 年 8 月 15 日 日本投降**。
18	
19	## 為什麼重要
20	
21	整場戰爭裡，大約二十萬名台灣人以軍人或軍中雇員的身分為日本服役，其中三萬多人死亡。也有少數台灣人到中國加入抗日的一方。
22	
23	<hepta-color type="text" color="yellow">這表示 1945 年兩邊相遇時，各自帶著相反的戰爭記憶。在中國來的人眼裡，台灣人說日語、穿日本衣服，像是被敵人同化的人。在台灣人眼裡，自己是被動員、被轟炸、也餓過肚子的戰爭受害者。這個落差是理解二二八的必要背景。</hepta-color>
24	
25	延伸閱讀：周婉窈《海行兮的年代》、吳濁流《亞細亞的孤兒》。

## Note 41: 台灣 1945-1949：從歡迎祖國到二二八，再到政府遷台

- id: `1758da33-669c-4420-a91a-76af78a44c0e`
- created: 2026-11-25T16:19:34.265Z
- last_edited: 2026-11-26T01:33:06.505Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1945-1949：從歡迎祖國到二二八，再到政府遷台" [1758da33-669c-4420-a91a-76af78a44c0e] 27 lines
--- Databases ---
none
1	# 台灣 1945-1949：從歡迎祖國到二二八，再到政府遷台
2	
3	<hepta-color type="text" color="yellow">多數台灣人在 1945 年是真心歡迎新政府的。不到一年半，這份期待就變成全島的抗爭和軍隊的鎮壓。</hepta-color>
4	
5	## 大事
6	
7	- **1945 年 10 月 25 日 接收**：陳儀代表同盟國在台北接受日軍投降，成立行政長官公署。這個機關把行政、立法、司法和軍事權集中在長官一人手上，和日本的總督很像。
8	
9	- **1945-47 接收的問題**：官員貪污，重要職位很少給台灣人。米、糖被運往中國支援內戰，物價飛漲。
10	
11	- **1947 年 2 月 28 日 二二八事件**：前一天在台北查緝私菸時打傷小販、誤殺路人，隔天抗議群眾遭到開槍，抗爭擴散到全島。<hepta-color type="text" color="yellow">各地仕紳組成處理委員會提出改革要求。3 月 8 日起軍隊從中國增援登陸，展開鎮壓和逮捕。行政院 1992 年報告估計的死亡人數是一萬八千到兩萬八千人。</hepta-color>
12	
13	- **1949 年 5 月 20 日 戒嚴**：之後持續了三十八年。
14	
15	- <hepta-color type="text" color="yellow">**1949 年 6 月 新台幣**</hepta-color><hepta-color type="text" color="yellow">：舊台幣四萬元換新台幣一元。</hepta-color>
16	
17	- **1949 年 10 月 古寧頭戰役**：國軍在金門擊退登陸的解放軍。
18	
19	- <hepta-color type="text" color="yellow">**1949 年 12 月 中央政府遷到台北**</hepta-color><hepta-color type="text" color="yellow">：前後有一百多萬軍民從中國來到台灣，當時台灣的人口大約六百萬。</hepta-color>
20	
21	## 為什麼重要
22	
23	二二八消滅或嚇退了一整代本地的領導人物。活下來的人學到的是不要碰政治。
24	
25	<hepta-color type="text" color="yellow">「本省人」和「外省人」的分界也在這時定型。這條線在之後幾十年是台灣政治最主要的分歧。</hepta-color>
26	
27	延伸閱讀：陳翠蓮《重構二二八》、葛超智《被出賣的臺灣》。

## Note 42: 台灣 1950-1971：在美國保護下的戒嚴統治與經濟起飛

- id: `9638c50a-7d10-4fb9-b12a-6f5ab14b243f`
- created: 2026-11-25T16:19:34.281Z
- last_edited: 2026-11-26T01:33:55.402Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1950-1971：在美國保護下的戒嚴統治與經濟起飛" [9638c50a-7d10-4fb9-b12a-6f5ab14b243f] 29 lines
--- Databases ---
none
1	# 台灣 1950-1971：在美國保護下的戒嚴統治與經濟起飛
2	
3	<hepta-color type="text" color="yellow">韓戰讓美國決定保住台灣。國民黨政府得到安全和援助，對內用戒嚴和情治機關維持統治，同時把經濟做了起來。</hepta-color>
4	
5	## 大事
6	
7	- **1950 年 6 月 美國第七艦隊進入台灣海峽**：韓戰爆發兩天後，美國總統杜魯門下令阻止兩岸互相攻擊。
8	
9	- <hepta-color type="text" color="yellow">**1951 《舊金山和約》**</hepta-color><hepta-color type="text" color="yellow">：日本放棄對台灣和澎湖的權利，但條文沒有寫明交給誰。</hepta-color>
10	
11	- **1949-53 土地改革**：三七五減租、公地放領、耕者有其田。佃農拿到土地，地主階級的力量被削弱。
12	
13	- <hepta-color type="text" color="yellow">**1950 年代 白色恐怖高峰**</hepta-color><hepta-color type="text" color="yellow">：以肅清共產黨為名，大量逮捕、監禁和處決政治嫌疑者。</hepta-color>
14	
15	- **1954 《中美共同防禦條約》**，**1958 八二三砲戰**：解放軍兩度大規模砲擊金門。
16	
17	- **1960 雷震案**：《自由中國》雜誌的雷震想組反對黨，被以叛亂罪名判刑十年。
18	
19	- **1965 美援結束**，**1966 高雄加工出口區**：經濟轉向出口導向的輕工業。
20	
21	- **1971 退出聯合國**。
22	
23	## 為什麼重要
24	
25	政府宣稱自己代表全中國，所以 1947 年在中國選出的中央民意代表不用改選，稱為「萬年國會」。這個「法統」同時是它在國際上佔有中國席位、在國內不必面對選舉的理由。
26	
27	土地改革能做成，一個原因是推動的人和台灣的地主沒有利害關係。同樣的改革，國民黨在中國做不下去。
28	
29	延伸閱讀：若林正丈《戰後臺灣政治史》、林孝庭《意外的國度》。

## Note 43: 台灣 1972-1988：外交孤立逼出本土化與反對運動

- id: `a9d8bc79-0806-43d1-854a-dc85373ee336`
- created: 2026-11-25T16:19:34.295Z
- last_edited: 2026-11-26T01:35:42.204Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1972-1988：外交孤立逼出本土化與反對運動" [a9d8bc79-0806-43d1-854a-dc85373ee336] 29 lines
--- Databases ---
none
1	# 台灣 1972-1988：外交孤立逼出本土化與反對運動
2	
3	失去聯合國席位和美國的承認之後，「代表全中國」的說法撐不下去了。政權必須在台灣內部重新找到正當性，反對力量也在這時成形。
4	
5	## 大事
6	
7	- <hepta-color type="text" color="yellow">**1972 蔣經國擔任行政院長**</hepta-color><hepta-color type="text" color="yellow">：開始起用台灣籍的政治人物，並增加在台灣選出的中央民意代表名額</hepta-color>。
8	
9	- **1974 十大建設**：高速公路、港口、鋼鐵和石化工業。
10	
11	- <hepta-color type="text" color="yellow">**1977 中壢事件**</hepta-color><hepta-color type="text" color="yellow">：民眾抗議選舉作票，包圍並燒毀警察分局。「黨外」（國民黨以外的反對人士）在這次選舉大有斬獲。</hepta-color>
12	
13	- **1979 年 1 月 美國斷交**，4 月美國國會通過《台灣關係法》，規定繼續提供防禦性武器。
14	
15	- **1979 年 12 月 美麗島事件**：黨外人士在高雄的集會演變成衝突，領導人被軍法審判。替他們辯護的律師後來成為民進黨的主力。
16	
17	- <hepta-color type="text" color="yellow">**1980 新竹科學園區設立**</hepta-color><hepta-color type="text" color="yellow">，</hepta-color><hepta-color type="text" color="yellow">**1987 台積電成立**</hepta-color><hepta-color type="text" color="yellow">。</hepta-color>
18	
19	- **1986 民主進步黨成立**：當時組黨仍然違法，蔣經國決定不取締。
20	
21	- **1987 年 7 月 解除戒嚴**，11 月開放民眾到中國探親。
22	
23	- **1988 年 1 月 蔣經國去世**：李登輝繼任，他是第一位在台灣出生的總統。
24	
25	## 為什麼重要
26	
27	<hepta-color type="text" color="yellow">解嚴是幾股力量一起推出來的：黨外一次次用選舉和街頭施壓，美國國會批評人權問題，中產階級壯大，蔣經國晚年也判斷繼續壓制的代價太高。只講其中一個原因都不完整。</hepta-color>
28	
29	延伸閱讀：吳乃德等《百年追求》、若林正丈《戰後臺灣政治史》。

## Note 44: 台灣 1989-2000：十年內完成民主化，沒有流血

- id: `a2b77771-67ee-4432-8444-f96f26460e01`
- created: 2026-11-25T16:19:34.317Z
- last_edited: 2026-11-26T01:36:39.134Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 1989-2000：十年內完成民主化，沒有流血" [a2b77771-67ee-4432-8444-f96f26460e01] 27 lines
--- Databases ---
none
1	# 台灣 1989-2000：十年內完成民主化，沒有流血
2	
3	<hepta-color type="text" color="yellow">台灣用修憲和選舉，把一個為全中國設計的威權體制，改成由台灣人民直接選出國會和總統的體制。</hepta-color>
4	
5	## 大事
6	
7	- **1990 野百合學運**：學生在中正紀念堂靜坐，要求解散國民大會、廢除臨時條款。李登輝接見學生並承諾改革。
8	
9	- **1991 終止動員戡亂時期**：廢除臨時條款，等於官方承認內戰狀態結束，不再把北京當成叛亂團體。同年國民大會全面改選，萬年國會結束。
10	
11	- <hepta-color type="text" color="yellow">**1992 立法院全面改選**</hepta-color><hepta-color type="text" color="yellow">。同年修改刑法第一百條，主張台灣獨立不再是犯罪。兩岸的民間授權機構在香港會談。</hepta-color>
12	
13	- **1993 辜汪會談**：兩岸第一次正式的高層接觸，在新加坡舉行。
14	
15	- **1996 第一次總統直選**：李登輝在飛彈威脅下當選。
16	
17	- <hepta-color type="text" color="yellow">**1999 「特殊的國與國關係」**</hepta-color><hepta-color type="text" color="yellow">：李登輝這樣定位兩岸，一般稱為兩國論。</hepta-color>
18	
19	- **2000 第一次政黨輪替**：民進黨的陳水扁當選總統。
20	
21	## 為什麼重要
22	
23	總統直選改變了主權的實際內容。選民的範圍就是台灣、澎湖、金門、馬祖，政府的權力從這群人來。若林正丈把這個過程叫做「中華民國臺灣化」。
24	
25	<hepta-color type="text" color="yellow">認同也在這十年快速移動。政治大學的長期調查裡，自認是「台灣人」的比例從 1992 年不到兩成開始一路上升，只認為自己是「中國人」的比例則持續下降。</hepta-color>
26	
27	延伸閱讀：任雪麗 *Politics in Taiwan*、王甫昌《當代臺灣社會的族群想像》。

## Note 45: 台灣 2001-2012：政治上對立，經濟上越靠越近

- id: `17114e65-3d7d-45a9-9b33-c0b2a7769df4`
- created: 2026-11-25T16:19:34.331Z
- last_edited: 2026-11-26T01:37:43.250Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 2001-2012：政治上對立，經濟上越靠越近" [17114e65-3d7d-45a9-9b33-c0b2a7769df4] 25 lines
--- Databases ---
none
1	# 台灣 2001-2012：政治上對立，經濟上越靠越近
2	
3	兩次政黨輪替證明民主制度站穩了。同一時間，<hepta-color type="text" color="yellow">台灣的工廠和資金大量移往中國，兩岸經濟綁得比任何時候都緊。</hepta-color>
4	
5	## 大事
6	
7	- **2002 加入世界貿易組織**。同年陳水扁提出「一邊一國」。
8	
9	- **2004 陳水扁連任**：選舉和第一次全國性公投同一天舉行。
10	
11	- <hepta-color type="text" color="yellow">**2005 國民黨主席連戰訪問中國**</hepta-color><hepta-color type="text" color="yellow">：這是 1949 年以來兩黨領導人第一次見面。同年修憲，立法委員席次減半，選舉制度改成單一選區兩票制。</hepta-color>
12	
13	- <hepta-color type="text" color="yellow">**2008 第二次政黨輪替**</hepta-color><hepta-color type="text" color="yellow">：國民黨的馬英九當選。兩岸開放直航和中國觀光客來台。</hepta-color>
14	
15	- **2010 《兩岸經濟合作架構協議》（ECFA）**：降低一部分商品的關稅。
16	
17	- **2012 馬英九連任**。
18	
19	## 為什麼重要
20	
21	這段時間出現一個到今天都沒有解開的結構：<hepta-color type="text" color="yellow">台灣出口有四成左右賣到中國和香港，最重要的安全威脅也來自同一個地方。</hepta-color>
22	
23	<hepta-color type="text" color="yellow">「九二共識」這個詞也是在這時成為焦點。它指的是 1992 年香港會談的結果。國民黨的說法是「一個中國，各自表述」，北京只講前半句，民進黨不承認有這個共識。</hepta-color>這個詞本身是 2000 年才被提出來的。
24	
25	延伸閱讀：林夏如 *Taiwan's China Dilemma*、任雪麗 *The Tiger Leading the Dragon*。

## Note 46: 台灣 2012 之後：社會對經濟整合踩煞車，晶片成為新的籌碼

- id: `6f097962-d3c4-4cc5-8846-4fa75d749a65`
- created: 2026-11-25T16:19:34.345Z
- last_edited: 2026-11-26T01:38:41.045Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台灣 2012 之後：社會對經濟整合踩煞車，晶片成為新的籌碼" [6f097962-d3c4-4cc5-8846-4fa75d749a65] 27 lines
--- Databases ---
none
1	# 台灣 2012 之後：社會對經濟整合踩煞車，晶片成為新的籌碼
2	
3	年輕世代在民主制度下長大，多數把台灣當成自己的國家。他們對「靠近中國」的疑慮，改變了政治的走向。
4	
5	## 大事
6	
7	- **2014 太陽花運動**：學生和公民團體佔領立法院二十多天，反對《兩岸服務貿易協議》在審查不足的情況下通過。協議最後沒有生效。
8	
9	- **2015 馬習會**：馬英九和習近平在新加坡見面，是 1949 年以來兩岸領導人第一次會面。
10	
11	- <hepta-color type="text" color="yellow">**2016 第三次政黨輪替**</hepta-color><hepta-color type="text" color="yellow">：民進黨的蔡英文當選，民進黨也第一次拿下立法院過半席次。她不接受「九二共識」，北京中斷了官方聯繫管道。</hepta-color>
12	
13	- <hepta-color type="text" color="yellow">**2020 蔡英文連任**</hepta-color><hepta-color type="text" color="yellow">：得票八百一十七萬，是歷來最高。前一年香港的抗議對這次選舉影響很大。</hepta-color>
14	
15	- **2022 裴洛西訪台**：之後解放軍在台灣周圍演習，並持續以軍機軍艦施壓。
16	
17	- <hepta-color type="text" color="yellow">**2024 賴清德當選**</hepta-color><hepta-color type="text" color="yellow">：民進黨第一次連續三屆執政，但在立法院沒有過半。</hepta-color>
18	
19	## 為什麼重要
20	
21	<hepta-color type="text" color="yellow">民意調查長期顯示，多數人選擇某種形式的「維持現狀」，立刻統一和立刻獨立都是少數。要讀懂這個數字：它反映的是在武力威脅下的務實選擇，不等於大家對現狀滿意。</hepta-color>
22	
23	<hepta-color type="text" color="yellow">台積電在先進晶片上的地位，讓台灣的安全第一次和全世界的供應鏈直接綁在一起。這是保護還是風險，</hepta-color>目前沒有定論。
24	
25	這張卡的內容大約到 2024 年為止。更近的發展要自己查新聞補上。
26	
27	延伸閱讀：卜睿哲 *Difficult Choices*、Miller《晶片戰爭》。

## Note 47: 1895 年之後政治和經濟分開發展，文化上的聯繫沒有斷

- id: `bc0b0929-63a0-4e9b-8e51-358f8b2d4d37`
- created: 2026-11-26T01:57:40.289Z
- last_edited: 2026-11-26T02:14:38.060Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "1895 年之後政治和經濟分開發展，文化上的聯繫沒有斷" [bc0b0929-63a0-4e9b-8e51-358f8b2d4d37] 21 lines
--- Databases ---
none
1	# 1895 年之後政治和經濟分開發展，文化上的聯繫沒有斷
2	
3	來源卡：<hepta-mention type="card" id="33f3abc5-074c-46ab-9c89-490f5837c969">交會 1895-1911：一紙條約把兩邊分開，各自走上不同的現代化</hepta-mention>
4	
5	**你的看法**：根本已經是兩個不同的發展了吧。
6	
7	## 同意的部分
8	
9	在國家的層次上是的。法律、貨幣、軍隊、學校、鐵路，兩邊從 1895 年起各做各的，而且台灣那一套是照日本的需要設計的。
10	
11	## 要保留的部分
12	
13	- <hepta-color type="text" color="yellow">多數台灣人仍然說閩南語和客語、拜同樣的神、用漢字、照舊辦祭祖和婚喪。日本到 1937 年才開始強力壓制這些。</hepta-color>
14	
15	- <hepta-color type="text" color="yellow">條約給台灣居民兩年時間選擇要不要離開。最後離開的只有幾千人，不到人口的百分之一。留下來多半是因為家和田都在這裡，不代表選擇了日本。</hepta-color>
16	
17	- 有一部分讀書人繼續關心中國。梁啟超 1911 年來台灣時，林獻堂等人熱烈接待。
18	
19	## 比較準確的說法
20	
21	1895 年分開的是國家，文化沒有跟著分開。後來的認同問題難解，就是因為這兩層沒有對齊。

## Note 48: 1945 年之後被強加的是官方的國族認同和國語，漢人文化本來就在

- id: `cd1cbe59-3fff-41df-9d78-4029bdcbf509`
- created: 2026-11-26T01:57:40.320Z
- last_edited: 2026-11-26T02:16:44.795Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "1945 年之後被強加的是官方的國族認同和國語，漢人文化本來就在" [cd1cbe59-3fff-41df-9d78-4029bdcbf509] 27 lines
--- Databases ---
none
1	# 1945 年之後被強加的是官方的國族認同和國語，漢人文化本來就在
2	
3	來源卡：<hepta-mention type="card" id="a63ab4e1-33cf-4b6e-ae82-59ff3a133fc1">交會 1945-1949：兩邊重新合在一起四年，然後分成兩個政權</hepta-mention>
4	
5	**你的看法**：台灣本來就有當地的人民，他們或許是被強迫帶入「中華文化」，不管是國民黨還是共產黨。
6	
7	## 先分清楚兩群人
8	
9	- <hepta-color type="text" color="yellow">1945 年台灣約六百萬人，絕大多數是十七到十九世紀移民來的漢人後代。他們本來就有漢人的語言、信仰和習俗，「中華文化」對他們來說不算外來。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">原住民族約佔百分之二到三。對他們來說，清朝、日本、中華民國帶來的文化都是外來的，「強加」這個詞完全成立。</hepta-color>
12	
13	## 被強加的是什麼
14	
15	- <hepta-color type="text" color="yellow">一種官方版本的認同：你是中國人，中華民國代表全中國，歷史和地理課教的是長江黃河。</hepta-color>
16	
17	- <hepta-color type="text" color="yellow">國語政策：學校禁止說台語、客語和原住民語，日語也被禁。受日本教育的一代一夕之間變成不識字的人。</hepta-color>
18	
19	- <hepta-color type="text" color="yellow">對本地歷史的忽略：課本裡幾乎沒有台灣。</hepta-color>
20	
21	所以比較準確的說法是：國民黨強加的是一套以中國大陸為中心的國家認同，同時壓低了本地的語言和記憶。
22	
23	## 你這段話最站得住的地方
24	
25	「沒有人問過台灣人」這一點，從 1895 年的《馬關條約》、1943 年的《開羅宣言》到 1949 年都成立。台灣人第一次能用選票表達意見，要等到 1990 年代。
26	
27

## Note 49: 1989 年學生抗議的是通膨、官倒和沒有說話的管道

- id: `8cbf31b4-4bbd-4659-972d-b20eb3fb5109`
- created: 2026-11-26T01:54:48.019Z
- last_edited: 2026-11-26T02:10:20.480Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "1989 年學生抗議的是通膨、官倒和沒有說話的管道" [8cbf31b4-4bbd-4659-972d-b20eb3fb5109] 31 lines
--- Databases ---
none
1	# 1989 年學生抗議的是通膨、官倒和沒有說話的管道
2	
3	來源卡：<hepta-mention type="card" id="071fa5dc-70c8-496d-b9da-de85f884d5a1">中國 1989-2000：六四之後，只開放經濟，不開放政治</hepta-mention>
4	
5	## 學生具體抗議什麼？經濟不是起飛了嗎？
6	
7	經濟成長是真的，但好處分得很不公平，而且 1988 年出了大問題。
8	
9	- **通貨膨脹**：1988 年政府放開物價，官方公布的物價漲幅接近兩成，城市出現搶購和擠兌。
10	
11	- **官倒**：當時同一種物資有計畫價和市場價兩種價格。有關係的官員和子弟用低價拿貨、高價轉賣。這是民眾最恨的事。
12	
13	- **沒有管道**：報紙不能報導這些問題，也沒有合法的方式表達不滿。
14	
15	<hepta-color type="text" color="yellow">導火線是 1989 年 4 月 15 日胡耀邦去世。他是被迫下台的改革派領導人，學生藉悼念他上街。4 月 26 日《人民日報》社論把學生運動定性為「動亂」，學生要求撤回，衝突升高。</hepta-color>
16	
17	<hepta-color type="text" color="yellow">學生的要求包括：重新評價胡耀邦、新聞自由、公布領導人及家屬的財產、和政府平等對話、承認學生自己組成的組織。5 月 13 日開始絕食，5 月 20 日北京戒嚴。</hepta-color>
18	
19	死亡人數到今天沒有可信的官方數字，各方估計從數百到數千人。
20	
21	## 為什麼民主國家政治放鬆不會亡黨？
22	
23	因為在民主國家，黨和國家是分開的。在中共的體制裡，兩者綁在一起。
24	
25	- 民主國家的政黨輸了選舉，失去的是執政權。黨還在，下次可以贏回來。
26	
27	- <hepta-color type="text" color="yellow">列寧式政黨直接控制軍隊、法院、媒體和人事。體制裡沒有「下台之後還能存在」的設計。</hepta-color><hepta-color type="text" color="yellow">**開放競爭一旦輸了，失去的是全部，領導人還可能被追究過去的事。**</hepta-color>
28	
29	用系統來比喻：民主制度內建了替換元件的機制，換掉執政黨不用停機。黨國體制把黨寫死成整個系統的相依元件，拔掉它系統就起不來。
30	
31	所以「放鬆就會亡黨」是中共看蘇聯得到的結論，並不是通則。反例就在台灣：國民黨開放之後在 2000 年輸掉政權，2008 年又贏回來。

## Note 50: 2008 年之後中國菁英更相信自己的模式，網路防火牆也在這十年築成

- id: `289f4bb3-9784-468b-be17-51eefb0afbf5`
- created: 2026-11-26T01:54:48.039Z
- last_edited: 2026-11-26T02:11:44.383Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "2008 年之後中國菁英更相信自己的模式，網路防火牆也在這十年築成" [289f4bb3-9784-468b-be17-51eefb0afbf5] 35 lines
--- Databases ---
none
1	# 2008 年之後中國菁英更相信自己的模式，網路防火牆也在這十年築成
2	
3	來源卡：<hepta-mention type="card" id="0ffff891-6075-48f1-bd2e-88be808e12d8">中國 2001-2012：加入世界貿易組織，成為世界工廠</hepta-mention>
4	
5	## 「西方模式走下坡」是什麼意思？
6	
7	指 2008 年金融危機讓「市場自由、政府少管」這套做法失去光環。
8	
9	- 危機是從美國的房貸和華爾街開始的。美國和歐洲陷入衰退，政府花大錢救銀行，之後歐洲又出現債務危機。
10	
11	- 中國用四兆人民幣的刺激方案撐住，成長率維持在百分之九左右。
12	
13	- 不少中國官員和學者因此認為：由國家主導的「中國模式」不比西方差，西方沒有資格再當老師。
14	
15	後果是 2009 年前後中國對外的姿態變硬，國內談政治改革的聲音變小。
16	
17	要補一點：這個判斷有過度自信的成分。四兆刺激留下的地方債務和房地產泡沫，是今天中國經濟問題的來源之一。
18	
19	## 網路防火牆的來龍去脈
20	
21	它是一層一層築起來的，每一層都對應一次黨感到的威脅。
22	
23	- 1994 年中國接上國際網路。1996 到 1997 年規定所有國際流量必須經過國家管理的出入口。
24	
25	- 1998 年公安部啟動「金盾工程」，2000 年代分階段上線。
26	
27	- <hepta-color type="text" color="yellow">1999 年法輪功信眾包圍中南海。他們靠網路和電子郵件串連，黨因此警覺到網路的動員能力。</hepta-color>
28	
29	- 2003 到 2005 年，前蘇聯國家接連發生「顏色革命」。
30	
31	- 2009 年 7 月新疆烏魯木齊發生騷亂後，Facebook 和 Twitter 被封。YouTube 同年稍早已被封。2010 年 Google 因為審查和駭客攻擊問題退出中國的搜尋市場。
32	
33	<hepta-color type="text" color="yellow">技術上主要有四種手段：DNS 污染、封鎖 IP、偵測到關鍵字後送出 TCP reset 中斷連線、深度封包檢測。牆內另外靠平台責任制，要求網路公司自己審查用戶內容。</hepta-color>
34	
35	<hepta-color type="text" color="yellow">一個副作用：外國對手被擋在外面，百度、騰訊、阿里巴巴在受保護的市場裡長大。</hepta-color>

## Note 51: 中蘇分裂的根源是中國不肯當蘇聯的小弟

- id: `26b12a50-e12a-4ccb-9e04-dd2b1583f3a6`
- created: 2026-11-26T01:54:47.970Z
- last_edited: 2026-11-26T02:08:45.208Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "中蘇分裂的根源是中國不肯當蘇聯的小弟" [26b12a50-e12a-4ccb-9e04-dd2b1583f3a6] 19 lines
--- Databases ---
none
1	# 中蘇分裂的根源是中國不肯當蘇聯的小弟
2	
3	來源卡：<hepta-mention type="card" id="10b3905e-7f1e-4820-b079-552555d97483">中國 1950-1971：新國家用一場接一場的運動改造社會</hepta-mention>
4	
5	**提問**：這個分裂的原因是什麼？
6	
7	- <hepta-color type="text" color="yellow">**路線之爭**</hepta-color><hepta-color type="text" color="yellow">：1956 年赫魯雪夫批判已經去世的史達林，並主張和西方「和平共處」。毛澤東認為這是背叛革命，而且批判個人崇拜等於間接威脅他自己。</hepta-color>
8	
9	- <hepta-color type="text" color="yellow">**主權之爭**</hepta-color><hepta-color type="text" color="yellow">：1958 年蘇聯提議在中國設軍用電台、組聯合艦隊。毛澤東認為這是要控制中國。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">**核武**</hepta-color><hepta-color type="text" color="yellow">：蘇聯原本答應提供原子彈的樣品和技術，1959 年反悔。</hepta-color>
12	
13	- **行動不合**：1958 年中國砲擊金門前沒有和蘇聯商量。1959 年中國和印度發生邊界衝突，蘇聯保持中立。
14	
15	- <hepta-color type="text" color="yellow">**決裂**</hepta-color><hepta-color type="text" color="yellow">：1960 年蘇聯撤走全部專家。1969 年兩國在珍寶島發生武裝衝突。</hepta-color>
16	
17	**為什麼對台灣重要**
18	
19	中蘇成為敵人，中國才有理由找美國。1972 年尼克森訪中和 1979 年美國斷交都是從這裡來的。

## Note 52: 北京在 1979 年改喊和平統一，是打不下來，也是不想打

- id: `e388c687-472b-40d6-afd8-66ec0150fbdc`
- created: 2026-11-26T01:54:47.997Z
- last_edited: 2026-11-26T02:08:59.683Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "北京在 1979 年改喊和平統一，是打不下來，也是不想打" [e388c687-472b-40d6-afd8-66ec0150fbdc] 25 lines
--- Databases ---
none
1	# 北京在 1979 年改喊和平統一，是打不下來，也是不想打
2	
3	來源卡：<hepta-mention type="card" id="0a0c0e2f-3b70-4530-905d-aeb1bf9cc01c">中國 1972-1988：先和美國和解，再改革開放</hepta-mention>
4	
5	**提問**：這是因為中國那時想著重經濟發展嗎？還是其實也無力解放台灣？
6	
7	兩個原因都成立。
8	
9	## 打不下來
10	
11	- 解放軍缺少渡海登陸需要的船和空中優勢。
12	
13	- 美台的共同防禦條約到 1979 年底才終止，之後美國還有《台灣關係法》。
14	
15	- 北邊要防蘇聯。1979 年 2 月中國自己又和越南打了一仗。
16	
17	## 不想打
18	
19	- <hepta-color type="text" color="yellow">鄧小平要搞經濟，需要和平的環境，也需要美國、日本和海外華人的資金與技術。</hepta-color>
20	
21	- <hepta-color type="text" color="yellow">北京估計台灣失去美國的承認後會越來越孤立，時間站在自己這邊，可以等它來談。</hepta-color>
22	
23	## 要注意
24	
25	北京從來沒有承諾放棄使用武力。1979 年改的是優先順序，底線沒有動。

## Note 53: 台積電是十多年產業政策的結果；中共目前不具備走蔣經國那條路的條件

- id: `6237d25c-c8a6-42e9-997b-d66fbb248d4f`
- created: 2026-11-26T01:57:40.454Z
- last_edited: 2026-11-26T02:28:46.842Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "台積電是十多年產業政策的結果；中共目前不具備走蔣經國那條路的條件" [6237d25c-c8a6-42e9-997b-d66fbb248d4f] 37 lines
--- Databases ---
none
1	# 台積電是十多年產業政策的結果；中共目前不具備走蔣經國那條路的條件
2	
3	來源卡：<hepta-mention type="card" id="a9d8bc79-0806-43d1-854a-dc85373ee336">台灣 1972-1988：外交孤立逼出本土化與反對運動</hepta-mention>
4	
5	## 怎麼會突然成立台積電？
6	
7	其實不突然。政府從 1973 年開始一步步鋪路。
8	
9	- 1973 年成立工業技術研究院（工研院）。
10	
11	- 1974 年，經濟部長孫運璿和旅美工程師潘文淵等人決定發展積體電路。1976 年向美國 RCA 買技術，派一批年輕工程師去受訓。
12	
13	- 1980 年工研院把成果轉成公司，就是聯華電子。同年設立新竹科學園區。
14	
15	- 1985 年政府請在德州儀器當過資深副總裁的張忠謀回來當工研院院長。
16	
17	- 1987 年台積電成立。行政院開發基金出資將近一半，荷蘭飛利浦出資兩成多，其餘由政府找本地企業湊齊。
18	
19	背景是 1970 年代的石油危機和外交挫敗。政府判斷靠便宜勞力的出口撐不久，必須往技術升級。
20	
21	<hepta-color type="text" color="yellow">張忠謀的關鍵想法是「專業晶圓代工」：只幫別人製造，不設計自己的晶片，所以不會和客戶競爭。沒有工廠的晶片設計公司因此可以存在，後來的 Nvidia 和高通都是這種公司。</hepta-color>
22	
23	## 中共有可能上演解嚴的戲碼嗎？
24	
25	我的判斷是短期內看不到條件。這是判斷，不是事實。
26	
27	| 條件 | 1980 年代的國民黨 | 現在的中共 |
28	| --- | --- | --- |
29	| 外部壓力 | 安全和市場都靠美國，美國國會的批評有分量 | 不依賴任何外國保護 |
30	| 選舉經驗 | 1950 年起就辦地方選舉，知道自己選得贏 | 沒有競爭性的選舉 |
31	| 有組織的反對者 | 有黨外，可以談判 | 任何組織一出現就被消滅 |
32	| 開放後的預期 | 預期還能繼續執政，事實上也執政到 2000 年 | 從蘇聯學到的教訓是開放就會垮 |
33	| 領導人 | 蔣經國晚年選擇放手 | 習近平選擇集中權力 |
34	
35	<hepta-color type="text" color="yellow">政治學者 Dan Slater 和 Joseph Wong 在 </hepta-color><hepta-color type="text" color="yellow">*From Development to Democracy*</hepta-color><hepta-color type="text" color="yellow">（2022）裡主張：威權政黨比較可能在自己還強、有把握開放後不會輸的時候讓步。國民黨符合這個條件。</hepta-color>
36	
37	但不能說永遠不可能。政權轉型很難預測，1980 年代的中國也真的討論過政治改革。

## Note 54: 國民黨政府在 1949 年 12 月遷到台北

- id: `163b6c67-fd02-4f27-8e85-ca18f8513ea9`
- created: 2026-11-26T01:54:47.947Z
- last_edited: 2026-11-26T01:54:47.947Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "國民黨政府在 1949 年 12 月遷到台北" [163b6c67-fd02-4f27-8e85-ca18f8513ea9] 17 lines
--- Databases ---
none
1	# 國民黨政府在 1949 年 12 月遷到台北
2	
3	來源卡：<hepta-mention type="card" id="026ce5a7-b994-4a72-8ea4-a00d706aebfb">中國 1945-1949：內戰四年，國民黨失去大陸</hepta-mention>
4	
5	**提問**：是哪一年國民黨退守台灣的？
6	
7	- 1949 年 12 月 7 日，行政院決議把中央政府遷到台北。
8	
9	- 12 月 10 日，蔣介石從成都飛到台灣。
10	
11	撤退是整年陸續發生的。
12	
13	- 1948 年底起，故宮文物和中央銀行的黃金分批運到台灣。
14	
15	- 1949 年 4 月南京失守後，政府先後搬到廣州、重慶、成都，最後才到台北。
16	
17	- 到台灣之後還在退：1950 年放棄海南島和舟山群島，1955 年撤出大陳島。之後實際控制的範圍就是台灣、澎湖、金門、馬祖。

## Note 55: 改走非武力路線，主要是武裝抵抗已經走不通，教育提供的是工具

- id: `5c224368-4863-497c-b0e9-66d0fad33547`
- created: 2026-11-26T01:57:40.368Z
- last_edited: 2026-11-26T02:23:45.470Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "改走非武力路線，主要是武裝抵抗已經走不通，教育提供的是工具" [5c224368-4863-497c-b0e9-66d0fad33547] 23 lines
--- Databases ---
none
1	# 改走非武力路線，主要是武裝抵抗已經走不通，教育提供的是工具
2	
3	來源卡：<hepta-mention type="card" id="62aa7751-ccda-44e3-8d41-a2f3ef1db754">台灣 1912-1936：從武裝抵抗轉向政治運動，「台灣人」的意識出現</hepta-mention>
4	
5	**你的看法**：這時候的日本教育對我們現在影響蠻大的，人民素養有起來，才會用這種非武力的方式訴求。
6	
7	## <hepta-color type="text" color="yellow">對的部分</hepta-color>
8	
9	<hepta-color type="text" color="yellow">教育確實給了工具。識字、日語、報紙，還有到東京留學的機會，讓這一代人能寫請願書、辦雜誌、組團體。</hepta-color>
10	
11	## 要修正的部分
12	
13	- 改變路線的第一個原因是打不贏。1915 年噍吧哖事件有上千人被殺或被處死<hepta-color type="text" color="yellow">，大家看到用武力對抗現代軍警沒有機會。這是策略上的選擇。</hepta-color>
14	
15	- <hepta-color type="text" color="yellow">思想的來源不只有日本。第一次世界大戰後美國總統威爾遜提出民族自決，1919 年朝鮮發生三一運動，愛爾蘭在爭取自治，日本本土也正處在政黨政治比較開放的「大正民主」時期。</hepta-color>台灣留學生是在東京接觸到這些的。
16	
17	- 殖民教育有上限。台灣人讀公學校，日本人讀小學校，升學名額很少。1920 年前後台灣學齡兒童的就學率只有四分之一左右，1944 年才超過七成。
18	
19	- 原住民的情況不同。1930 年的霧社事件就是武裝反抗。
20	
21	## 留一個問題給你
22	
23	如果素養是主因，為什麼教育更普及的 1937 到 1945 年，政治運動反而消失了？

## Note 56: 日本向外擴張是學當時的列強，用民族性解釋不了

- id: `819e929f-35a8-4461-bc3c-2b9e776ca303`
- created: 2026-11-26T01:57:40.346Z
- last_edited: 2026-11-26T02:23:22.894Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "日本向外擴張是學當時的列強，用民族性解釋不了" [819e929f-35a8-4461-bc3c-2b9e776ca303] 37 lines
--- Databases ---
none
1	# 日本向外擴張是學當時的列強，用民族性解釋不了
2	
3	來源卡：<hepta-mention type="card" id="b3305fb2-4508-455e-9437-5a667e427fda">台灣 1895-1911：日本用軍隊和警察建立殖民統治</hepta-mention>
4	
5	**提問**：日本還有別的殖民地嗎？為什麼要向外殖民？這跟他們的文化有什麼關聯？
6	
7	## 其他殖民地
8	
9	- <hepta-color type="text" color="yellow">1879 年：琉球王國被併入日本，成為沖繩縣。</hepta-color>
10	
11	- 1905 年：庫頁島南部、關東州（遼東半島南端的租借地）。
12	
13	- <hepta-color type="text" color="yellow">1910 年：併吞朝鮮。</hepta-color>
14	
15	- 1914 年起：太平洋上的南洋群島。
16	
17	- <hepta-color type="text" color="yellow">1932 年：在中國東北扶植滿洲國。</hepta-color>
18	
19	## 為什麼擴張
20	
21	- **安全**：<hepta-color type="text" color="yellow">日本在 1850 年代被美國用軍艦逼著開港、簽不平等條約。</hepta-color><hepta-color type="text" color="yellow">**它的結論是，在那個時代不當強國就會變成別人的殖民地。**</hepta-color>
22	
23	- **資源和市場**：工業化需要煤、鐵、米、糖，日本本土不夠。
24	
25	- **地位**：當時有殖民地才算列強。
26	
27	- **制度**：明治憲法下軍隊直接對天皇負責，內閣管不住。1930 年代軍方越來越能自己決定開戰。
28	
29	## 和文化的關係
30	
31	我不同意用「民族性」來解釋。
32	
33	- <hepta-color type="text" color="yellow">英國、法國、比利時在同一時期也很講禮儀，照樣殖民。個人有沒有禮貌，和國家對外做什麼，是兩個層次的事。</hepta-color>
34	
35	- <hepta-color type="text" color="yellow">同一個社會的紀律和服從，可以用來排隊，也可以用來動員打仗。決定方向的是制度和教育內容。</hepta-color>
36	
37	- <hepta-color type="text" color="yellow">你現在看到的日本是 1945 年戰敗之後的日本：新憲法放棄戰爭，軍隊受文人控制，教育內容改過。</hepta-color>

## Note 57: 日本打到南洋是為了石油和橡膠，台灣人被送去是因為兵力不夠

- id: `1a946895-e12b-495d-8165-b1de9ababd09`
- created: 2026-11-26T01:57:40.393Z
- last_edited: 2026-11-26T02:24:05.501Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "日本打到南洋是為了石油和橡膠，台灣人被送去是因為兵力不夠" [1a946895-e12b-495d-8165-b1de9ababd09] 25 lines
--- Databases ---
none
1	# <hepta-color type="text" color="yellow">日本打到南洋是為了石油和橡膠</hepta-color>，台灣人被送去是因為兵力不夠
2	
3	來源卡：<hepta-mention type="card" id="191e03a5-be46-4c9c-bedf-3522d4d7c05e">台灣 1937-1945：台灣人被動員去打日本的戰爭</hepta-mention>
4	
5	**提問**：這一段是為什麼要去南洋打仗？
6	
7	## 日本為什麼南下
8	
9	- <hepta-color type="text" color="yellow">日本在中國的戰爭拖了四年打不完，石油、橡膠、錫大多靠進口。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">1941 年日軍進駐法屬中南半島南部後，美國凍結日本資產並禁運石油。日本的存油只夠用一兩年。</hepta-color>
12	
13	- <hepta-color type="text" color="yellow">日本決定南下搶荷屬東印度（今天的印尼）的油田。為了不讓美國艦隊攔阻，先在 1941 年 12 月偷襲珍珠港，接著攻下菲律賓、馬來亞、新加坡和印尼。</hepta-color>
14	
15	- 戰線拉得太長，日本本國的兵不夠用，開始動員殖民地的人。
16	
17	## 為什麼是台灣人和原住民
18	
19	- 台灣的位置最靠近南洋，總督府本來就把它定位成「南進基地」。
20	
21	- 日軍認為原住民熟悉山林，適合叢林作戰，所以把高砂義勇隊派到菲律賓和新幾內亞。
22	
23	- <hepta-color type="text" color="yellow">名義上是「志願」。實際上有警察和學校的壓力，有薪餉的吸引，也有人想藉此證明自己和日本人平等。</hepta-color>
24	
25	- 很多台灣人去當的是軍中的工人、翻譯和戰俘營看守。戰後有一百多名台灣人因此被同盟國當成戰犯判刑。

## Note 58: 晚清的三場對外戰爭各有原因：貿易規則、修約、日本崛起

- id: `227a580f-be73-4934-9554-f0946c36db08`
- created: 2026-11-26T01:54:47.888Z
- last_edited: 2026-11-26T02:00:22.660Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "晚清的三場對外戰爭各有原因：貿易規則、修約、日本崛起" [227a580f-be73-4934-9554-f0946c36db08] 41 lines
--- Databases ---
none
1	# 晚清的三場對外戰爭各有原因：貿易規則、修約、日本崛起
2	
3	來源卡：<hepta-mention type="card" id="1c6ffb54-675f-40fa-9665-95e447f38439">中國 1840-1894：清帝國在外患與內亂中自救</hepta-mention>
4	
5	## 為什麼會打仗？是各國想瓜分中國嗎？
6	
7	1840 年還不是。英國當時要的是貿易條件，還沒有要領土。
8	
9	- 清朝只開放廣州一個口岸，外國商人只能透過指定的行商交易。
10	
11	- 英國買大量茶葉，卻賣不出等值的貨，白銀一直流向中國。英國商人改賣印度產的鴉片，白銀開始倒流。
12	
13	- 1839 年林則徐在廣州沒收並銷毀鴉片，英國以保護貿易和商人為理由出兵。
14	
15	「瓜分」是 1895 年之後的事。清朝敗給日本，列強看出它很弱，才在 1897 到 1898 年搶著劃租借地和勢力範圍。
16	
17	那場內戰（太平天國）的原因在國內：人口在十八世紀翻了一倍多、土地不夠、地方官府腐敗，再加上洪秀全的宗教號召。
18	
19	## 第一次已經簽了條約，為什麼還有第二次？
20	
21	因為第一次的條約雙方都不滿意。
22	
23	- <hepta-color type="text" color="yellow">英國覺得拿到的太少：只有五個口岸、不能進內地、鴉片還沒有合法化、北京不讓外國使節常駐。</hepta-color>
24	
25	- <hepta-color type="text" color="yellow">清朝把條約當成一時的讓步，執行時能拖就拖，例如不讓英國人進廣州城。</hepta-color>
26	
27	- 英國在 1854 年要求修約被拒。1856 年廣州官府登上「亞羅號」船抓人，英國拿這件事當開戰理由。法國以一名傳教士在廣西被殺為理由加入。
28	
29	更深的原因是兩邊對「國與國怎麼往來」想法不同。清朝的制度是朝貢，外國是來進貢的下位者。英國要的是地位平等的條約關係。
30	
31	## 怎麼突然和日本打起來？歐洲各國呢？
32	
33	日本在 1868 年明治維新後，用了二十多年建起新式陸海軍，所以對清朝來說並不突然。
34	
35	- <hepta-color type="text" color="yellow">朝鮮是清朝的屬國。日本認為朝鮮如果被別的強國控制，自己的安全就有危險，也想把朝鮮納入自己的勢力。</hepta-color>
36	
37	- <hepta-color type="text" color="yellow">1894 年朝鮮發生東學黨農民起事，清朝和日本都出兵，事後日本不肯撤，戰爭爆發。</hepta-color>
38	
39	- 歐洲各國在旁邊看。戰後日本要拿遼東半島，俄、德、法三國出面逼它還給清朝（三國干涉還遼），接著自己向清朝要租借地。
40	
41

## Note 59: 本省人和外省人是用 1945 年前後來台灣的時間分的

- id: `b92d410f-786d-4973-9359-c54e50ed1365`
- created: 2026-11-26T01:57:40.414Z
- last_edited: 2026-11-26T02:24:57.758Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "本省人和外省人是用 1945 年前後來台灣的時間分的" [b92d410f-786d-4973-9359-c54e50ed1365] 29 lines
--- Databases ---
none
1	# 本省人和外省人是用 1945 年前後來台灣的時間分的
2	
3	來源卡：<hepta-mention type="card" id="1758da33-669c-4420-a91a-76af78a44c0e">台灣 1945-1949：從歡迎祖國到二二八，再到政府遷台</hepta-mention>
4	
5	**提問**：所謂的本省、外省是什麼意思？
6	
7	## 定義
8	
9	- <hepta-color type="text" color="yellow">**本省人**</hepta-color><hepta-color type="text" color="yellow">：1945 年以前就住在台灣的漢人和他們的後代，主要是福佬人（說台語）和客家人。原住民族通常另外算。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">**外省人**</hepta-color><hepta-color type="text" color="yellow">：1945 到 1949 年前後從中國各省來台灣的人和他們的後代，當時佔人口一成多。</hepta-color>
12	
13	這兩個詞來自中華民國的角度：台灣是一個省，所以有「本省」和「外省」。
14	
15	## 為什麼變成政治分歧
16	
17	- 二二八和之後的鎮壓。
18	
19	- <hepta-color type="text" color="yellow">權力分配：中央政府、軍隊和公家機關的高層長期以外省人為主，中央民意代表不用改選。</hepta-color>
20	
21	- 語言：學校和媒體只准用國語，台語和客語被壓制。
22	
23	- 居住：很多外省軍人和眷屬住在眷村，和本地社會接觸少。
24	
25	## 兩個要補的地方
26	
27	- <hepta-color type="text" color="yellow">外省人不等於統治者。多數是低階士兵，不少人是被抓來當兵的，一輩子沒能回家。白色恐怖的受害者裡，外省人的比例也很高。</hepta-color>
28	
29	- <hepta-color type="text" color="yellow">這條線現在淡很多了。幾代通婚之後很難分，身分證上的「籍貫」在 1992 年改成出生地。</hepta-color>

## Note 60: 民主和共產思想同時出現，是因為共和失敗後大家都在找救國的方法

- id: `ec8daab2-25fc-4a2c-9b1c-46530258446c`
- created: 2026-11-26T01:54:47.917Z
- last_edited: 2026-11-26T01:54:47.917Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "民主和共產思想同時出現，是因為共和失敗後大家都在找救國的方法" [ec8daab2-25fc-4a2c-9b1c-46530258446c] 25 lines
--- Databases ---
none
1	# 民主和共產思想同時出現，是因為共和失敗後大家都在找救國的方法
2	
3	來源卡：<hepta-mention type="card" id="4e5eb043-7a00-4f01-841a-e739ea27d05f">中國 1912-1936：共和國成立了，但沒有人能統一國家</hepta-mention>
4	
5	**提問**：這一段民主跟共產思想為什麼會同時在中國萌芽？國共第一次合作是要合作什麼？
6	
7	## 為什麼同時出現
8	
9	- 1912 年的共和很快變成軍閥割據。讀書人的結論是光換掉皇帝不夠，要換一套思想。自由主義、無政府主義、社會主義同時被引進來試。
10	
11	- 1919 年巴黎和會把山東交給日本，很多人對英、美、法這些民主國家失望。
12	
13	- 1917 年俄國革命剛成功。蘇俄又宣布願意放棄沙皇時代在中國的特權（後來沒有完全做到），看起來是唯一平等對待中國的強國。馬克思主義因此吸引了一批人。
14	
15	要修正一點：當時的國民黨並不等於「民主」。孫中山主張先由黨訓練人民（訓政），之後才實行憲政。國民黨和共產黨在組織上都學蘇聯。
16	
17	## 第一次合作（1924-1927）合作什麼
18	
19	- 共同目標：打倒軍閥、統一中國、反對帝國主義。
20	
21	- 蘇聯出錢、出武器、派顧問。孫中山需要這些援助來建軍隊。
22	
23	- 做法是共產黨員以個人身分加入國民黨。兩黨一起辦黃埔軍校，校長是蔣介石，周恩來在政治部任職。
24	
25	- 結局：北伐打到上海後，蔣介石在 1927 年 4 月清除共產黨人，合作破裂。

## Note 61: 清朝算不算中國有爭論；中共沒有統治過台灣是事實，但它的主張靠的是繼承

- id: `7a641b69-851b-4ed6-b676-7a0ca5c6fc2e`
- created: 2026-11-26T01:57:40.243Z
- last_edited: 2026-11-26T02:13:56.566Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "清朝算不算中國有爭論；中共沒有統治過台灣是事實，但它的主張靠的是繼承" [7a641b69-851b-4ed6-b676-7a0ca5c6fc2e] 31 lines
--- Databases ---
none
1	# 清朝算不算中國有爭論；中共沒有統治過台灣是事實，但它的主張靠的是繼承
2	
3	來源卡：<hepta-mention type="card" id="f500b5ff-c43b-4ca0-bd16-d825900f6974">交會 1840-1894：台灣是清帝國最晚才認真經營的邊疆</hepta-mention>
4	
5	**你的看法**：清朝算是中國嗎？如果算改朝換代，那中國共產黨從古至今沒有統治過台灣。
6	
7	## 清朝算不算中國
8	
9	- <hepta-color type="text" color="yellow">清朝是滿洲人建立的帝國，統治範圍包含漢地、滿洲、蒙古、西藏、新疆，對各地用不同的方式統治。</hepta-color>
10	
11	- 清朝在對外條約裡用過「中國」自稱。中華民國和中華人民共和國也都主張自己繼承了清朝的領土。
12	
13	- <hepta-color type="text" color="yellow">有一派史學家（稱為新清史）強調清朝是多民族帝國，不能簡單等於漢人的中國。中國學界多數反對這個看法。</hepta-color>
14	
15	- <hepta-color type="text" color="yellow">「中國」作為一個有固定邊界、人民有共同認同的現代國家，是十九世紀末以後才成形的觀念。</hepta-color>拿它去套更早的時代，本來就會對不上。
16	
17	## 你說對的部分
18	
19	中華人民共和國從 1949 年成立到今天，沒有一天統治過台灣。這是事實。
20	
21	## 要補上的部分
22	
23	北京的主張並不建立在「我統治過」上面。它的論證有三步：
24	
25	1. 台灣在 1945 年歸還中國。
26	
27	2. 1949 年中華人民共和國取代中華民國，成為代表中國的唯一政府。
28	
29	3. 所以中國對台灣的權利由它繼承。
30	
31	要反駁它，光說「沒統治過」不夠。爭點在第一步（1945 年的移交在法律上完成了沒有）和第二步（中華民國是不是已經不存在）。

## Note 62: 美國保台灣是為了圍堵共產勢力，韓戰是讓它改變主意的事件

- id: `c77fbf51-4b10-443f-9237-e3170e39b010`
- created: 2026-11-26T01:57:40.434Z
- last_edited: 2026-11-26T02:25:44.080Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "美國保台灣是為了圍堵共產勢力，韓戰是讓它改變主意的事件" [c77fbf51-4b10-443f-9237-e3170e39b010] 25 lines
--- Databases ---
none
1	# 美國保台灣是為了圍堵共產勢力，韓戰是讓它改變主意的事件
2	
3	來源卡：<hepta-mention type="card" id="9638c50a-7d10-4fb9-b12a-6f5ab14b243f">台灣 1950-1971：在美國保護下的戒嚴統治與經濟起飛</hepta-mention>
4	
5	**提問**：這關美國什麼事？怎麼突然要援助台灣？
6	
7	## 從放手到介入
8	
9	- 1950 年 1 月，美國的立場是放手。總統杜魯門公開說不介入台灣，國務卿艾奇遜畫的西太平洋防線也沒有包含台灣和南韓。
10	
11	- 1950 年 6 月 25 日北韓進攻南韓。美國的判斷變成：共產陣營在亞洲全面擴張，下一個可能就是台灣。
12	
13	- 台灣如果落到敵對的一方手上，會威脅日本、沖繩到菲律賓這條防線。麥克阿瑟把台灣形容成「不沉的航空母艦」。
14	
15	- 6 月 27 日杜魯門下令第七艦隊進入台灣海峽。命令是雙向的：阻止解放軍攻台，也阻止國軍反攻大陸。
16	
17	## 援助的內容
18	
19	- 1951 到 1965 年的經濟援助總共約十五億美元，平均每年一億左右，另外還有軍事援助。
20	
21	- 這筆錢穩住了物價和外匯，也支持了電力、肥料和紡織業。
22	
23	## 要記住的一點
24	
25	杜魯門在同一份聲明裡說，台灣未來的地位要等太平洋恢復安全、對日和約簽訂，或由聯合國考慮後再決定。「台灣地位未定」的說法是從這裡來的。

## Note 63: 習近平的目標是在黨的領導下完成「民族復興」，評價他要先決定用哪一把尺

- id: `267704a2-ce3c-4e37-8bba-2aaadd080884`
- created: 2026-11-26T01:54:48.061Z
- last_edited: 2026-11-26T02:12:51.279Z
- whiteboards: Brief Intro About China & Taiwan
- change: new since 2026-11-18; full text was not in the prior snapshot

card "習近平的目標是在黨的領導下完成「民族復興」，評價他要先決定用哪一把尺" [267704a2-ce3c-4e37-8bba-2aaadd080884] 51 lines
--- Databases ---
none
1	# 習近平的目標是在黨的領導下完成「民族復興」，評價他要先決定用哪一把尺
2	
3	來源卡：<hepta-mention type="card" id="9166ee55-53b2-43dc-aa0d-d31f389dbf03">中國 2012 之後：習近平集中權力，對內對外都轉硬</hepta-mention>
4	
5	**提問**：習近平的野心到底是什麼？優缺點、遇到的危機有哪些？客觀上他是好的領導人嗎？
6	
7	## 他要什麼
8	
9	- <hepta-color type="text" color="yellow">保住共產黨的統治。他多次提到蘇聯垮台的教訓。</hepta-color>
10	
11	- <hepta-color type="text" color="yellow">在 2049 年建國一百年前完成「中華民族偉大復興」：經濟、科技、軍力都達到世界前列。</hepta-color>
12	
13	- 統一台灣。他把這件事列為復興的一部分。
14	
15	## 做成的事
16	
17	- <hepta-color type="text" color="yellow">反貪腐處分了大量官員，同時也清掉了政敵。</hepta-color>
18	
19	- <hepta-color type="text" color="yellow">軍隊改組，海軍快速擴張。</hepta-color>
20	
21	- <hepta-color type="text" color="yellow">電動車、太陽能、高鐵等產業做到世界領先。</hepta-color>
22	
23	- 2020 年宣布消除農村的極端貧困。
24	
25	## 代價和危機
26	
27	- 取消任期限制後，沒有人知道接班怎麼安排。
28	
29	- <hepta-color type="text" color="yellow">權力集中在一個人，下面的人不敢報壞消息。這和大躍進饑荒的資訊問題是同一種機制。</hepta-color>
30	
31	- <hepta-color type="text" color="yellow">房地產泡沫破裂、地方債務、年輕人失業，人口從 2022 年開始減少。</hepta-color>
32	
33	- 清零政策拖了三年，在 2022 年底突然放棄。
34	
35	- 新疆的大規模拘禁，香港的自由被收回。
36	
37	- 和美國、鄰國的關係惡化，先進晶片被管制出口。
38	
39	## 他是好的領導人嗎
40	
41	這個問題沒有客觀答案，因為要先決定用什麼標準。
42	
43	| 標準 | 評價 |
44	| --- | --- |
45	| 黨的控制力 | 比前任強很多 |
46	| 國力與產業 | 有明顯成果，也累積了債務和人口問題 |
47	| 制度能不能自己糾錯 | 變差 |
48	| 人民的自由 | 明顯倒退 |
49	| 對台灣 | 風險升高 |
50	
51	這張表的評語是我的判斷，不是定論。資訊大約到 2024 年。

