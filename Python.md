def main():
  print "Hello World!"
  
if __name__== "__main__":
  main()

print "Guru99"

def main():
  print("Hello World!")
  
main()
print("Guru99")

>>> m = re.match(r"(\w+) (\w+)", "Isaac Newton, physicist")
>>> m.group(0)       # The entire match
'Isaac Newton'
>>> m.group(1)       # The first parenthesized subgroup.
'Isaac'
>>> m.group(2)       # The second parenthesized subgroup.
'Newton'
>>> m.group(1, 2)    # Multiple arguments give us a tuple.
('Isaac', 'Newton')

>>> ot = subprocess.Popen(["ipconfig"], stdout = subprocess.PIPE)
>>> str = ot.communicate()[0]
str.splitlines()
s = ls[1].decode("utf-8")
