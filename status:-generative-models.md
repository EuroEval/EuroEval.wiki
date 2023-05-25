 Lang  | Model                                        | Data         | Task                 | Result
-------|----------------------------------------------|--------------|----------------------|---------
 multi | north/t5_base_scand3M                        | swerec       | text-classification  | PASSED
 multi | north/t5_base_scand3M                        | angry-tweets | text-classification  | PASSED
 multi | north/t5_base_scand3M                        | norec        | text-classification  | 1
 multi | north/t5_base_scand3M                        | scala-sv     | text-classification  | PASSED
 multi | north/t5_base_scand3M                        | scala-da     | text-classification  | PASSED
 multi | north/t5_base_scand3M                        | scala-nb     | text-classification  | PASSED
 multi | north/t5_base_scand3M                        | scala-nn     | text-classification  | PASSED
 multi | north/t5_base_scand3M                        | scala-is     | text-classification  | 3
 multi | north/t5_base_scand3M                        | scala-fo     | text-classification  | 0
 multi | north/t5_base_scand3M                        | speed        | speed                | 2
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
 da    | flax-community/dansk-gpt-wiki                | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 da    | flax-community/dansk-gpt-wiki                | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 da    | flax-community/dansk-gpt-wiki                | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 da    | flax-community/dansk-gpt-wiki                | speed        | speed                | PASSED
 no    | pere/norwegian-gpt2-social                   | swerec       | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | dane         | token-classification | PASSED
 no    | pere/norwegian-gpt2-social                   | angry-tweets | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | norec        | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | suc3         | token-classification | PASSED
 no    | pere/norwegian-gpt2-social                   | norne-nb     | token-classification | PASSED
 no    | pere/norwegian-gpt2-social                   | norne-nn     | token-classification | PASSED
 no    | pere/norwegian-gpt2-social                   | mim-gold-ner | token-classification | PASSED
 no    | pere/norwegian-gpt2-social                   | wikiann-fo   | token-classification | PASSED
 no    | pere/norwegian-gpt2-social                   | scala-sv     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | scala-da     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | scala-nb     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | scala-nn     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | scala-is     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | scala-fo     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-social                   | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2-social                   | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2-social                   | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2-social                   | speed        | speed                | PASSED
 en    | gpt2                                         | swerec       | text-classification  | PASSED
 en    | gpt2                                         | dane         | token-classification | PASSED
 en    | gpt2                                         | angry-tweets | text-classification  | PASSED
 en    | gpt2                                         | norec        | text-classification  | PASSED
 en    | gpt2                                         | suc3         | token-classification | PASSED
 en    | gpt2                                         | norne-nb     | token-classification | PASSED
 en    | gpt2                                         | norne-nn     | token-classification | PASSED
 en    | gpt2                                         | mim-gold-ner | token-classification | PASSED
 en    | gpt2                                         | wikiann-fo   | token-classification | PASSED
 en    | gpt2                                         | scala-sv     | text-classification  | PASSED
 en    | gpt2                                         | scala-da     | text-classification  | PASSED
 en    | gpt2                                         | scala-nb     | text-classification  | PASSED
 en    | gpt2                                         | scala-nn     | text-classification  | PASSED
 en    | gpt2                                         | scala-is     | text-classification  | PASSED
 en    | gpt2                                         | scala-fo     | text-classification  | PASSED
 en    | gpt2                                         | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | gpt2                                         | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | gpt2                                         | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | gpt2                                         | speed        | speed                | PASSED
 no    | pere/norwegian-gpt2                          | swerec       | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | dane         | token-classification | PASSED
 no    | pere/norwegian-gpt2                          | angry-tweets | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | norec        | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | suc3         | token-classification | PASSED
 no    | pere/norwegian-gpt2                          | norne-nb     | token-classification | PASSED
 no    | pere/norwegian-gpt2                          | norne-nn     | token-classification | PASSED
 no    | pere/norwegian-gpt2                          | mim-gold-ner | token-classification | PASSED
 no    | pere/norwegian-gpt2                          | wikiann-fo   | token-classification | PASSED
 no    | pere/norwegian-gpt2                          | scala-sv     | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | scala-da     | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | scala-nb     | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | scala-nn     | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | scala-is     | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | scala-fo     | text-classification  | PASSED
 no    | pere/norwegian-gpt2                          | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2                          | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2                          | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2                          | speed        | speed                | PASSED
 en    | EleutherAI/gpt-neo-125m                      | swerec       | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | dane         | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification"
 en    | EleutherAI/gpt-neo-125m                      | angry-tweets | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | norec        | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | suc3         | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | norne-nb     | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | norne-nn     | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | mim-gold-ner | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | wikiann-fo   | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 en    | EleutherAI/gpt-neo-125m                      | scala-sv     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-da     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-nb     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-nn     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-is     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scala-fo     | text-classification  | PASSED
 en    | EleutherAI/gpt-neo-125m                      | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | EleutherAI/gpt-neo-125m                      | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | EleutherAI/gpt-neo-125m                      | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 en    | EleutherAI/gpt-neo-125m                      | speed        | speed                | PASSED
 no    | pere/norwegian-gpt2-vgd                      | swerec       | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | dane         | token-classification | PASSED
 no    | pere/norwegian-gpt2-vgd                      | angry-tweets | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | norec        | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | suc3         | token-classification | PASSED
 no    | pere/norwegian-gpt2-vgd                      | norne-nb     | token-classification | PASSED
 no    | pere/norwegian-gpt2-vgd                      | norne-nn     | token-classification | PASSED
 no    | pere/norwegian-gpt2-vgd                      | mim-gold-ner | token-classification | PASSED
 no    | pere/norwegian-gpt2-vgd                      | wikiann-fo   | token-classification | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scala-sv     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scala-da     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scala-nb     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scala-nn     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scala-is     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scala-fo     | text-classification  | PASSED
 no    | pere/norwegian-gpt2-vgd                      | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2-vgd                      | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2-vgd                      | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | pere/norwegian-gpt2-vgd                      | speed        | speed                | PASSED
 sv    | birgermoell/swedish-gpt                      | swerec       | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | dane         | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | angry-tweets | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | norec        | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | suc3         | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | norne-nb     | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | norne-nn     | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | mim-gold-ner | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | wikiann-fo   | token-classification | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-sv     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-da     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-nb     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-nn     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-is     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scala-fo     | text-classification  | PASSED
 sv    | birgermoell/swedish-gpt                      | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | birgermoell/swedish-gpt                      | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | birgermoell/swedish-gpt                      | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | birgermoell/swedish-gpt                      | speed        | speed                | PASSED
 no    | flax-community/norsk-gpt-wiki                | swerec       | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | dane         | token-classification | PASSED
 no    | flax-community/norsk-gpt-wiki                | angry-tweets | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | norec        | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | suc3         | token-classification | PASSED
 no    | flax-community/norsk-gpt-wiki                | norne-nb     | token-classification | PASSED
 no    | flax-community/norsk-gpt-wiki                | norne-nn     | token-classification | PASSED
 no    | flax-community/norsk-gpt-wiki                | mim-gold-ner | token-classification | PASSED
 no    | flax-community/norsk-gpt-wiki                | wikiann-fo   | token-classification | PASSED
 no    | flax-community/norsk-gpt-wiki                | scala-sv     | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | scala-da     | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | scala-nb     | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | scala-nn     | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | scala-is     | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | scala-fo     | text-classification  | PASSED
 no    | flax-community/norsk-gpt-wiki                | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | flax-community/norsk-gpt-wiki                | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | flax-community/norsk-gpt-wiki                | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 no    | flax-community/norsk-gpt-wiki                | speed        | speed                | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | swerec       | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | dane         | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | angry-tweets | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | norec        | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | suc3         | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | norne-nb     | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | norne-nn     | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | mim-gold-ner | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | wikiann-fo   | token-classification | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForTokenClassification."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-sv     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-da     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-nb     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-nn     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-is     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scala-fo     | text-classification  | PASSED
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt_neox.configuration_gpt_neox.GPTNeoXConfig'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | LarsJonasson/pythia-410m-deduped-sft-swedish | speed        | speed                | PASSED
 sv    | flax-community/swe-gpt-wiki                  | swerec       | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | dane         | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | angry-tweets | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | norec        | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | suc3         | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | norne-nb     | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | norne-nn     | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | mim-gold-ner | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | wikiann-fo   | token-classification | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scala-sv     | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scala-da     | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scala-nb     | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scala-nn     | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scala-is     | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scala-fo     | text-classification  | PASSED
 sv    | flax-community/swe-gpt-wiki                  | scandiqa-da  | text-classification  | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | flax-community/swe-gpt-wiki                  | scandiqa-no  | text-classification  | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | flax-community/swe-gpt-wiki                  | scandiqa-sv  | text-classification  | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | flax-community/swe-gpt-wiki                  | speed        | speed                | PASSED
 multi | flax-community/nordic-gpt-wiki               | swerec       | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | dane         | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | angry-tweets | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | norec        | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | suc3         | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | norne-nb     | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | norne-nn     | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | mim-gold-ner | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | wikiann-fo   | token-classification | PASSED
 multi | flax-community/nordic-gpt-wiki               | scala-sv     | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | scala-da     | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | scala-nb     | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | scala-nn     | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | scala-is     | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | scala-fo     | text-classification  | PASSED
 multi | flax-community/nordic-gpt-wiki               | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 multi | flax-community/nordic-gpt-wiki               | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 multi | flax-community/nordic-gpt-wiki               | scandiqa-sv  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 multi | flax-community/nordic-gpt-wiki               | speed        | speed                | PASSED
 sv    | lunde/gpt2-snapsvisor                        | swerec       | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | dane         | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | angry-tweets | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | nore3c       | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | suc3         | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | norne-nb     | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | norne-nn     | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | mim-gold-ner | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | wikiann-fo   | token-classification | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scala-sv     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scala-da     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scala-nb     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scala-nn     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scala-is     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scala-fo     | text-classification  | PASSED
 sv    | lunde/gpt2-snapsvisor                        | scandiqa-da  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | lunde/gpt2-snapsvisor                        | scandiqa-no  | question-answering   | FIXED (upstream transformers) "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | lunde/gpt2-snapsvisor                        | scandiqa-sv  | question-answering   | FIXED (upstream trans "ValueError: Unrecognized configuration class <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'> for this kind of AutoModel: AutoModelForQuestionAnswering."
 sv    | lunde/gpt2-snapsvisor                        | speed        | speed                | PASSED
 sv    | dandanw/bloom-3b-sv                          | swerec       | text-classification  | ERROR "KeyError: 'transformer.h.23.mlp.dense_4h_to_h.bias'"
 en    | Isotonic/gpt_neox_225M                       | swerec       | text-classification  | ERROR "InvalidBenchmark: shape '[32, 1050, 12, 255]' is invalid for input of size 103219200"
 multi | ai-forever/mGPT                              | swerec       | text-classification  | ERROR "InvalidBenchmark: CUDA out of memory, even with a batch size of 1!"
 no    | NbAiLab/nb-gpt-j-6B                          | swerec       | text-classification  | ERROR "InvalidBenchmark: CUDA out of memory, even with a batch size of 1!"
 is    | jonfd/gpt2-igc-is                            | swerec       | text-classification  | ERROR "InvalidBenchmark: false INTERNAL ASSERT FAILED at "../c10/cuda/CUDAGraphsC10Utils.h":73, please report a bug to PyTorch. Unknown CUDA graph CaptureStatus32759"
 no    | NbAiLab/nb-gpt-j-6B-alpaca                   | swerec       | text-classification  | ERROR "InvalidBenchmark: CUDA out of memory, even with a batch size of 1!"
 no    | NbAiLab/nb-gpt-j-6B-norpaca                  | swerec       | text-classification  | ERROR "KeyError: 'transformer.h.10.attn.bias'"
 da    | peter-sk/gpt-neox-da                         | swerec       | text-classification  | ERROR "OverflowError: can't convert negative int to unsigned"