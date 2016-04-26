#Set RTTI - Minimal example

SConscript

~~~python
import nucleotide

Import('settings')


# Accumulate Atoms

## Enable exceptions
settings.accumulate( 'exception' )

## Set Run Time Type Information
settings.accumulate( 'RTTI', { 'enable': 'true' } )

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

~~~