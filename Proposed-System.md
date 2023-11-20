![image](https://github.com/sha-linimoorthy/Asymmetric-encryption/assets/109151905/9ab6834c-f12f-48c4-b24d-60434a4bd81e)

1) Key Pair Generation
The foundation of secure communication lies in the generation of an RSA (Rivest-Shamir-Adleman) key pair, consisting of a public key and a private key. The RSA algorithm, a widely used asymmetric encryption technique, involves generating a public key for encryption and a private key for decryption. This step sets the stage for secure information transfer. The public key, used to encrypt data, ensures that only the holder of the corresponding private key can decrypt the encrypted information.

2) Data Encryption
After the creation of the RSA key pair, sensitive data, intended for secure transmission or concealment, undergoes encryption using the obtained public key. This encryption process converts the data into an unreadable format, ensuring confidentiality and security during transmission. Utilizing asymmetric encryption helps prevent unauthorized access to the information while allowing secure sharing among intended recipients.

3) Image Selection
The system employs a technique known as steganography to conceal the encrypted data within an image. The choice of an image is crucial, as it acts as the cover medium for embedding the encrypted information. Factors such as the visual complexity, file format, and size of the image contribute to the efficacy of hiding the data without perceptible alterations to the image itself.

4) Preprocessing Steps
To seamlessly embed the encrypted data within the cover image, the image undergoes preprocessing steps. These steps involve adjustments like resizing, normalization, and other transformations ensuring the image's compatibility with the steganography process. Normalization helps maintain uniform data representation, while resizing allows the cover image to match the dimensions required for the concealed data's embedding.

5) CNN Modeling for Embedding
A Convolutional Neural Network (CNN) is employed to embed the encrypted data within the cover image effectively. The CNN model offers sophisticated algorithms that understand and learn features present in the images, enabling a more seamless and secure process for embedding data without compromising the integrity or visual quality of the cover image.

6) Data Embedding Process
Leveraging the trained CNN model, the encrypted data is embedded into the prepared cover image. The data embedding process involves strategically placing the encrypted information within the image's data, ensuring its concealment without causing any discernible changes in the visual aspects of the image.
7) Concealed Image Creation

The conclusion of the data embedding process yields a concealed image that appears visually unchanged but contains encrypted data within its structure. This concealed image serves as the carrier medium for securely transporting the encrypted information.

8) Data Extraction Preparation
To retrieve the hidden data from the concealed image, a second image intended for data extraction undergoes similar preprocessing steps. These steps align the image with the requirements for the extraction process, ensuring its compatibility with the retrieval mechanism used in the system.

9) Hidden Data Retrieval
Using the same CNN model trained for embedding, the prepared extraction image undergoes the retrieval process. The model extracts the concealed data from the cover image, effectively detecting and recovering the embedded information.

10) Decryption Process
The extracted, encrypted data is decrypted using the private key from the RSA key pair. The decryption process reverses the encryption procedure, ensuring the recovery of the original, decrypted information. This final step concludes the process, providing access to the intended, confidential data.
 
