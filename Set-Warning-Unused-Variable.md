#Set Warning - Unused Variable

**Note: This will suppress appearance of warning 'Unused Variable' **

SConscript

~~~python
import nucleotide

Import('settings')


# Accumulate Atoms
settings.accumulate( 'exception' )
settings.accumulate( 'compiler:warning', { 'unused-variable': 'disable'  } )

# Accumulate source
source = []
source +=   ['main.cpp']

# Make native environment
envProgram = nucleotide.Environment( settings ).native()

# Create program
program = envProgram.Program( target =  'main' + envProgram['PROGSUFFIX'], source = source  )

# ... and return!
Return( 'program' ) 
~~~

SConstruct
~~~python
import nucleotide

#make setting
settings = nucleotide.Settings( )

#Accumulate
# Nothing to accumulate. This is minimal

# Call
product = SConscript('./SConscript', exports=[ 'settings' ] )

#Make it defualt
Default( product )  
~~~

main.cpp
~~~c++
#include <cstdlib>
#include <iostream>
#include <iomanip>

using namespace std;

void f()
 {
   int i=0;
 }

void g()
 {
   int j=0;
 }

int main( int argc, char *argv[] )
 {
  f();
g();
  cout << "Hello World" << endl;


  return EXIT_SUCCESS;
 }

~~~