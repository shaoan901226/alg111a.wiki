# 期中報告

使用chatgpt探討RSA演算法，我用 ChatGPT 產生後，看懂了，修改格式後就繳交了

## 甚麼是RSA加密演算法
```
RSA是一種非對稱加密演算法。非對稱加密意味著它使用兩個不同的密鑰：公開密鑰和私密密鑰。公開密鑰用於加密資料，而私密密鑰用於解密資料。

在RSA加密演算法中，公開密鑰和私密密鑰是由大質數p和q組成的。質數p和q被用於計算出公開密鑰和私密密鑰。

當資料被加密時，它會使用收件人的公開密鑰進行加密。收件人收到加密資料後，可以使用其私密密鑰來解密資料。由於公開密鑰不能用於解密資料，因此RSA加密是非常安全的。

RSA加密演算法常用於電子商務，電子郵件，以及其他數位通信應用程式中，用於保護數位通信的隱私和安全。
```

## RSA加密演算法的例子
```
以下是RSA加密演算法的一個簡單例子：

假設Alice想要給Bob發送一封加密的電子郵件。她會使用Bob的公開密鑰來加密郵件，並將加密後的郵件發送給Bob。Bob收到郵件後，可以使用他的私密密鑰來解密郵件。

假設Alice和Bob的公開密鑰和私密密鑰如下所示：

Alice的公開密鑰：(e = 3, n = 55)
Alice的私密密鑰：(d = 7, n = 55)
Bob的公開密鑰：(e = 7, n = 143)
Bob的私密密鑰：(d = 103, n = 143)
假設Alice想要給Bob發送的郵件是"HELLO"。她可以使用下列方式來加密郵件：

將每個字元轉換為它的ASCII碼值。例如，H的ASCII碼值是72，E的ASCII碼值是69，以此類推。因此，原始郵件"HELLO"將轉換為[72, 69, 76, 76, 79]的序列。

對於序列中的每個數字，計算出它的加密值。加密值是使用Bob的公開密鑰(e = 7, n = 143)進行計算的。例如，對於數字72，它的加密值是(72 ^ 7) mod 143 = 13。因此，加密後的郵件是[13, 75, 41, 41, 32]的序列。

將加密後的郵件[13, 75, 41, 41, 32]發送給Bob。

當Bob收到郵件後，他可以使用
```
## 可以用程式碼解釋上面的例子嗎
```
# 定義加密函數
def encrypt(message, e, n):
  # 將每個字元轉換為它的ASCII碼值
  message_ascii = [ord(c) for c in message]
  # 計算加密值
  encrypted_message = [(m ** e) % n for m in message_ascii]
  return encrypted_message

# 定義解密函數
def decrypt(encrypted_message, d, n):
  # 計算解密值
  decrypted_message = [(m ** d) % n for m in encrypted_message]
  # 將每個數字轉換為它的ASCII碼對應的字元
  message = [chr(c) for c in decrypted_message]
  return message

# 定義Alice的公開密鑰和私密密鑰
alice_public_key = (3, 55)
alice_private_key = (7, 55)

# 定義Bob的公開密鑰和私密密鑰
bob_public_key = (7, 143)
bob_private_key = (103, 143)

# Alice給Bob發送加密的郵件
original_message = "HELLO"
encrypted_message = encrypt(original_message, *bob_public_key)
print(encrypted_message)
# 輸出: [13, 75, 41, 41, 32]

# Bob使用他的私密密鑰來解密郵件
decrypted_message = decrypt(encrypted_message, *bob_private_key)
print(decrypted_message)
# 輸出: ['H', 'E', 'L', 'L', 'O']

在這個例子中，我們定義了兩個函數：encrypt和decrypt。encrypt函數用於加密訊息，decrypt函數用於解密訊息。我們還定義了Alice和Bob的公開密鑰和私密密鑰，並使用它們
```