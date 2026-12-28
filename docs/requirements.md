ID	Requirement	Pass test
R1	A student can type a question on a web page.	Empty input shows a message.
R2	A covered question is answered from the approved FAQ.	Correct FAQ answer is displayed.
R3	An unknown question gets a safe reply.	"""I don't know"" message appears."
R4	If AI cannot be used, the app shows the FAQ text.	FAQ text appears.
R5	The API key is never in code or on GitHub.	Search repository for API key.
R6	A health page shows the app is running.	/health returns status ok.
## User stories

- As a student, I want quick answers
  so that I need not visit the office.

- As office staff, I want answers only
  from our FAQ so that rules stay correct.

- As a student, I want to see the source
  so that I can trust the answer.