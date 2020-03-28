import tensorflow as tf
import sklearn
import h5py


print (f'tf ${tf.__version__}')
print (f'tf ${sklearn.__version__}')
print (f'tf ${h5py.__version__}')


##https://github.com/rickiepark/GDL_code

#http://www.bloter.net/archives/311614

from google.colab import files
files.download('run/vae/0001_digits/params.pkl')

files.download('run/vae/0001_digits/weights/weights.h5')


https://itparksam.tistory.com/14