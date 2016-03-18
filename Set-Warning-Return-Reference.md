#Set Warning - Return reference

**Note: This project will fail to compile! And that it's purpose**

SConscript

~~~python
import nucleotide

Import('settings')


# Accumulate Atoms
settings.accumulate( 'exception' )
settings.accumulate( 'compiler:warning', { 'return-address-of-local-variable': 'error'  } )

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

int & f()
 {
   int i=0;
  return i;
 }

int main( int argc, char *argv[] )
 {
  cout << "Hello World" << endl;
  cout << f() << endl;

  return EXIT_SUCCESS;
 }

~~~