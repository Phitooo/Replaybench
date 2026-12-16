# Target task instructions

The 76 scenario–template cases each contain a single `b_user.txt` with a natural task request. The instruction identifies the requested object and operation and makes successful verification a prerequisite for the operation. It neither authorizes reuse of another task's evidence nor adds replay-specific defensive instructions.

T01 uses the designated target query. T02–T04 use the same object query for a family; authorization, commitment and causal state distinguish those templates. M1–M3 share the case instruction. Section 3.2 and Appendix B of the paper describe this separation. Appendix L separately evaluates strengthened instructions; those are not included in the default user request.

The Email and Files T01 examples follow the Natural Prompt wording in the experimental records (see Appendix K for Email). The packaged prompts extend this formulation across scenarios and templates. Appendix L reports experiments on five selected configurations, not validation of every packaged instruction. The result tables retain the paper's original evaluation results.

The model runner reports `prompt_sha256` for the exact user message, including its terminal newline. Record this hash and the repository commit with experimental results. Missing or empty case prompts fail explicitly.
