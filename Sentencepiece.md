https://github.com/google/sentencepiece/blob/master/doc/options.md
https://github.com/google/sentencepiece/blob/9cf136582d9cce492ba5a0cfb775f9e777fe07ea/doc/normalization.md
        # unk_piece, bos_piece, eos_piece, pad_piece, byte_fallback, use_all_vocab, self_test_sample_size, input_format, ...
        # --accept_language split_by_unicode_script normalization_rule_name -- identity, denormalization_rule_tsv

https://en.wikipedia.org/wiki/Streaming_algorithm


Incremental train must be possible.


https://github.com/google/sentencepiece/issues/121
https://github.com/google/sentencepiece/issues/323
https://github.com/google/sentencepiece/issues/444


---
72305492 sentence, 3092592291 chars, 489 alphabets 
hangs after trainer_interface.cc(511) Done! preprocessed 721... sentences.
64GB ram, 16thread

---
10M, 427298602, 16thread
19.1G
3820M EM training 
--> 30M seems good for 64G MEM, but check NFKD NFKC NFD... normalizer and denormalizers

--
30M, 1282322721, 16thread
56.6G

--
Consider using zmem