 Lang  | Model                                        | Data         | Task                 | Result
-------|----------------------------------------------|--------------|----------------------|---------
 da    | flax-community/dansk-gpt-wiki                | swerec       | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | dane         | token-classification | PASSED
 da    | flax-community/dansk-gpt-wiki                | angry-tweets | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | norec        | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | suc3         | token-classification | PASSED
 da    | flax-community/dansk-gpt-wiki                | norne-nb     | token-classification | PASSED
 da    | flax-community/dansk-gpt-wiki                | norne-nn     | token-classification | PASSED
 da    | flax-community/dansk-gpt-wiki                | mim-gold-ner | token-classification | PASSED
 da    | flax-community/dansk-gpt-wiki                | wikiann-fo   | token-classification | PASSED
 da    | flax-community/dansk-gpt-wiki                | scala-sv     | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | scala-da     | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | scala-nb     | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | scala-nn     | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | scala-is     | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | scala-fo     | text-classification  | PASSED
 da    | flax-community/dansk-gpt-wiki                | scandiqa-da  | question-answering   | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 da    | flax-community/dansk-gpt-wiki                | scandiqa-no  | question-answering   | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 da    | flax-community/dansk-gpt-wiki                | scandiqa-sv  | question-answering   | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | gpt2                                         | swerec       | text-classification  | PASSED
 en    | gpt2                                         | dane         | token-classification | PASSED
 en    | gpt2                                         | angry-tweets | text-classification  | PASSED
 en    | gpt2                                         | norec        | text-classification  | PASSED
 en    | gpt2                                         | suc3         | token-classification | PASSED
 en    | gpt2                                         | norne-nb     | token-classification | PASSED
 en    | gpt2                                         | norne-nn     | token-classification | PASSED
 en    | gpt2                                         | mim-gold-ner | token-classification | PASSED
 en    | gpt2                                         | scala-sv     | text-classification  | PASSED
 en    | gpt2                                         | scala-da     | text-classification  | PASSED
 en    | gpt2                                         | scala-nb     | text-classification  | PASSED
 en    | gpt2                                         | scala-nn     | text-classification  | 1
 en    | EleutherAI/gpt-neo-125m                      | swerec       | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | dane         | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification"
 en    | EleutherAI/gpt-neo-125m                      | angry-tweets | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | norec        | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | suc3         | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | norne-nb     | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | norne-nn     | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | mim-gold-ner | token-classification | 2 "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | wikiann-fo   | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | scala-sv     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-da     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-nb     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-nn     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-is     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-fo     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scandiqa-da  | question-answering   | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | EleutherAI/gpt-neo-125m                      | scandiqa-no  | question-answering   | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | EleutherAI/gpt-neo-125m                      | scandiqa-sv  | question-answering   | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | EleutherAI/gpt-neo-125m                      | speed        | speed                | PASSED
 sv    | birgermoell/swedish-gpt                      | swerec       | text-classfication   | PASSED
 sv    | birgermoell/swedish-gpt                      | dane         | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | angry-tweets | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | norec        | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | suc3         | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | norne-nb     | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | norne-nn     | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | mim-gold-ner | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | wikiann-fo   | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-sv     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-da     | text-classification  | 3
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | swerec       | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | dane         | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | angry-tweets | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | norec        | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | suc3         | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | norne-nb     | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | norne-nn     | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | mim-gold-ner | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | wikiann-fo   | token-classification | ERROR "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-sv     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-da     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-nb     | text-classification  | 4
 sv    | flax-community/swe-gpt-wiki                  | swerec       | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | dane         | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | angry-tweets | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | norec        | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | suc3         | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | norne-nb     | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | norne-nn     | token-classification | 5
 multi | flax-community/nordic-gpt-wiki               | swerec       | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | dane         | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | angry-tweets | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | norec        | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | suc3         | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | norne-nb     | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | norne-nn     | token-classification | 6
 sv    | lunde/gpt2-snapsvisor                        | swerec       | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | dane         | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | angry-tweets | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | nore3c       | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | suc3         | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | norne-nb     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | norne-nn     | text-classification  | 7
 en    | Isotonic/gpt_neox_225M                       | swerec       | text-classification  | ERROR "scandeval.exceptions.InvalidBenchmark: shape '[32, 1050, 12, 255]' is invalid for input of size 103219200"
 multi | ai-forever/mGPT                              | swerec       | text-classification  | ERROR "scandeval.exceptions.InvalidBenchmark: CUDA out of memory, even with a batch size of 1!"