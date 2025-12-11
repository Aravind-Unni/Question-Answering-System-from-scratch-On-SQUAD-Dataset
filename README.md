This work aims to build a Transformer architecture
Question Answering (QA) model trained on the Stanford Question Answering Dataset (SQuAD v2.0). Over 100,000 questions
taken from Wikipedia articles make up the dataset; responses are
text spans from the related portions. Aiming to precisely locate
the key answer segment, two Transformer-based model variants
were investigated: an encoder-only architecture that identifies
the most confident token in the context corresponding to the
question and an encoder–decoder architecture that generates
structured and contextually coherent answers by combining
information from both the question and the context. Whereas
the encoder-decoder model was evaluated using BLEU, ROUGEL, METEOR, F1 score, and Position Accuracy, the encoderonly model was evaluated using F1 score, Exact Match, Position
Accuracy, and Validation Span Percentage. This work shows how
well Transformer-based models improve QA system performance
by means o
