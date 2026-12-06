# Why Text Analytics and Python?

A talk deck on Python, natural language processing and text analytics — why Python became the language of data work, what NLP enables, and where the jobs are.

> **Original artifact:** [`TextAnalyticsInPython.pptx`](TextAnalyticsInPython.pptx) is the untouched original slide deck, preserved exactly as authored. It predates generative AI tooling — the slides were made by hand, not generated. This README is a text rendering of the same content so the talk is readable and searchable on GitHub; the `.pptx` remains the source of truth for layout and visuals.

---

## Slide 1 — Why Text Analytics and Python?

![Slide 1](slides/slide-01-1.png)

---

## Slide 2 — Why Python?

- Python is a general purpose programming language that was named after the Monty Python
- Python is simple and incredibly readable since closely resembles the English language.
- It’s a great language for beginners, all the way up to seasoned professionals.
- Python recently bumped Java as the language of choice in introductory programming courses with eight of the top 10 computer science departments now using Python to teach coding, as well as 27 of the top 39 schools.

---

## Slide 3 — Why Python?

- Because of Python’s use in the educational realm, there are a lot of libraries created for Python related to mathematics, physics , machine learning, data analytics ,web development ,natural processing…
- PBS, NASA and Reddit use Python for their websites.
- For the fourth year in a row, Python retains it's #1 dominance followed by Java, C++, and Javascript as per the survey conducted by over 600,000+ coding tests and challenges by over 2,000+ employers.

---

## Slide 4 — Why Python?

- This gives us a pretty valuable insight on what the trends are in hiring demand amongst tech companies for the upcoming years.
- Python is used as the main programming choice of Google, IBM, Oracle, Ubuntu, JP Morgan and in each of those companies and industries that work on data analytics , machine learning and applications.

---

## Slide 5

![Slide 5](slides/slide-05-1.png)

---

## Slide 6 — Why Natural Language Processing(NLP)

- Natural language processing is considered important because natural language is important.
- Google, Apple, Amazon, and Facebook with their respective messenger apps, personal assistants and voice apps need models and processes for getting chunks of information from voice or textual utterances and manipulating them inside a computer. These models’ catch-all name is natural language processing.

---

## Slide 7 — Some applications of NLP

---

## Slide 8 — Question Answering: IBM’s Watson

- Won Jeopardy on February 16, 2011!
- WILLIAM WILKINSON’S
- “AN ACCOUNT OF THE PRINCIPALITIES OFWALLACHIA AND MOLDOVIA”
- INSPIRED THIS AUTHOR’S
- MOST FAMOUS NOVEL
- Bram Stoker

---

## Slide 9 — Information Extraction

- Subject: curriculum meeting
- Date: June 12 - 2017
- To: Gopal
- Hi Gopal, we’ve now scheduled the curriculum meeting.
- It will be in V1 tomorrow from 10:00-11:30.
- -Kishore
- Create new Calendar entry
- Event:  Curriculum mtg
- Date:   Jun 12 - 2017
- Start:   10:00am
- End:    11:30am
- Where: V1

---

## Slide 10 — Sentiment Analysis

- nice and compact to carry!
- since the camera is small and light, I won't need to carry around those heavy, bulky professional cameras either!
- the camera feels flimsy, is plastic and very light in weight you have to be very delicate in the handling of this camera
- Size and weight
- Attributes:
- zoom
- affordability
- size and weight
- flash
- ease of use
- ✓
- ✗
- ✓

![Slide 10](slides/slide-10-1.png)

![Slide 10](slides/slide-10-2.jpg)

---

## Slide 11 — Machine Translation

- Fully automatic
- Helping human translators
- Enter Source Text:
- Translation from Stanford’s Phrasal:
- 这 不过 是 一 个 时间 的 问题 .
- This is only a matter of time.

![Slide 11](slides/slide-11-1.png)

---

## Slide 12 — Language Technology

- Coreference resolution
- Question answering (QA)
- Part-of-speech (POS) tagging
- Word sense disambiguation (WSD)
- Paraphrase
- Named entity recognition (NER)
- Parsing
- Summarization
- Information extraction (IE)
- Machine translation (MT)
- Dialog
- Sentiment analysis
- mostly solved
- making good progress
- still really hard
- Spam detection
- Let’s go to Agra!
- Buy V1AGRA …
- ✓
- ✗
- Colorless   green   ideas   sleep   furiously.
- ADJ         ADJ    NOUN  VERB      ADV
- Einstein met with UN officials in Princeton
- PERSON              ORG                      LOC
- You’re invited to our dinner party, Friday May 27 at 8:30
- PartyMay 27add
- Best roast chicken in San Francisco!
- The waiter ignored us for 20 minutes.
- Carter told Mubarak he shouldn’t run again.
- I need new batteries for my mouse.
- The 13th Shanghai International Film Festival…
- 第13届上海国际电影节开幕…
- The Dow Jones is up
- Housing prices rose
- Economy is good
- Q. How effective is ibuprofen in reducing fever in patients with acute febrile illness?
- I can see Alcatraz from the window!
- XYZ acquired ABC yesterday
- ABC has been taken over by XYZ
- Where is Citizen Kane playing in SF?
- Castro Theatre at 7:30. Do you want a ticket?
- The S&P500 jumped

![Slide 12](slides/slide-12-1.png)

![Slide 12](slides/slide-12-2.png)

![Slide 12](slides/slide-12-3.png)

![Slide 12](slides/slide-12-4.png)

![Slide 12](slides/slide-12-5.png)

![Slide 12](slides/slide-12-6.png)

---

## Slide 13 — Speech applications

- Speech recognition (Speech-to-text)
- Uses
- As a general interface to any text-based application
- Text dictation
- Speech understanding
- Not the same: computer must understand intention, not necessarily exact words
- Uses
- As a general interface to any application where meaning is important rather than text
- As part of speech translation

---

## Slide 14 — Speech Applications…

- Voice recognition
- Not really a linguistic issue
- But shares some of the techniques and problems
- Text-to-speech (Speech synthesis)
- Uses:
- Computer can speak to you
- Useful where user cannot look at (or see) screen

---

## Slide 15 — Text prediction

- Speed up word processing
- Facilitate text dictation
- At lexical level, already seen in SMS
- More sophisticated , might be based on corpus of previously seen texts
- Especially useful in repeated tasks
- Translation memory
- Authoring memory

---

## Slide 16 — Dialogue systems

- Computer enters a dialogue with user
- Usually specific cooperative task-oriented dialogue
- Often over the phone
- Examples?
- Usually speech-driven, but text also appropriate
- Modern application is automatic transaction processing
- Limited domain may simplify language aspect
- Domain ‘model’ will play a big part
- Simplest case: choose closest match from (hidden) menu of expected answers
- More realistic versions involve significant problems

---

## Slide 17 — Conversation machines

- Another old AI goal (cf. Turing test)
- Also (amazingly) for amusement
- Mainly speech, but also text based
- Early famous approaches include ELIZA, which showed what you could do by cheating
- Modern versions have a lot of NLP, especially discourse modelling, and focus on the language generation component

---

## Slide 18 — QA systems

- NL interface to knowledge database
- Handling queries in a natural way
- Must understand the domain
- Even if typed, dialogue must be natural
- Handling of anaphora
- e.g. When is the next flight to Sydney?
- And the one after?
- What about Melbourne then?
- 6.50
- 7.50
- 7.20
- OK I’ll take the last one.

---

## Slide 19 — NLP in finance

- Gather real-time intelligence on specific stocks
- Provide key hire alerts
- Monitor company sentiment
- Anticipate client concerns
- Upgrade quality of analyst reporting
- Understand and respond to news events

---

## Slide 20 — Career in NLP

- There are so many jobs in NLP as all of us speak.
- As the data on web increases beyond the capacity to handle we will need NLP algorithms to tackle all of it.
- Looking at innumerable applications , there are plenty of opportunities in some of the best industries.
- The application you saw are already there in the technology around you and is being refined by giants.
- So what are you waiting for?????
- Come and enroll for this short term course.

---

## Slide 21 — Skills you’ll need

- Simple linear algebra (vectors, matrices)
- Basic probability theory

## License

This deck and its Markdown rendering are licensed under
[CC BY 4.0](LICENSE). Original `.pptx` (c) 2019 Chandan Ritvik.
