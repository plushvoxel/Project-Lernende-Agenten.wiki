fairytales01 = "checkpoints/rnn_train_1541323847-0"  
meta01 = "checkpoints/rnn_train_1541323847-0.meta"
fairytales02 = "checkpoints/rnn_train_1541324674-12000000"  
meta02 =  "checkpoints/rnn_train_1541324674-12000000.meta"
fairytales03 = "checkpoints/rnn_train_1541324674-72000000"
meta03 = "checkpoints/rnn_train_1541324674-72000000.meta"

# use topn=10 for all but the last one which works with topn=2 for Shakespeare and topn=3 for Python
author = fairytales01

ncnt = 0
with tf.Session() as sess:
    new_saver = tf.train.import_meta_graph(meta01)
    new_saver.restore(sess, author)