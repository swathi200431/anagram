# anagram
str1 = "listen"
str2 = "silent"
str1 = str1.lower()
str2 = str2.lower()
if sorted(str1) == sorted(str2):
    print("The strings are anagrams.")
else:
    print("The strings are not anagrams.")
