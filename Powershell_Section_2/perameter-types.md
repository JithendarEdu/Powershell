#### types of parameters 
# test connection

Test-connection -computername
test-connection -ComputerName google.com -Quiet -count 1

# Hear the computer name is a "possitional parameter" it will work with out the correct possion .
test-connection  -quiet -count 1 -ComputerName google.com

