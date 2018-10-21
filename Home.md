**Description of folder structure:**

   -neurochat              #main folder project
         -Bin              #contains the executable files and libraries after compilation
         -CVTest           #test project to develop face recognition and image overlaying
         -packages         #contains Visual studio installed nuggets
         -resources        #contains resources used by the program, they must be copied to c:\resources
         -SharedMemClient  #test project that reads an integer (filter id) from shared memory (must execute after SharedMemCreator)
         -SharedMemCreator #test project that creates shared memory state and writes a variable to it variable can be modified by pressing 'w' or 's'
         -VCam            #Project that creates the virtual camera


**Compiling:**
    Copy resources to c:\resources  (this will be done automatically when compiling VCam)
    Shared Mem Client and Shared Mem Creator should compile right away
    CVTest might require adding opencv (ideally the packages folder should take care of that so that they will work right away)
    VCam, ideally it should compile stright away, if not it might required adding opencv or linking to direct show base classes (if so I'll explain later how to do this).
    

**Usage:**
   **Shared Mem Creator** creates the shared memory, and allows setting the variable to either 0 1 or 2 by pressing keys 'w' 's'
   **Shared Mem Client** reads the shared memory space and prints the value every 1s, it assumes Shared Mem Creator is running
   **CVTest  currently** it performs face detection and it does some basic overlaying. So far it uses rgba png images, although the alpha channel is treated as a mask by thersholding it so that: alpha == 0 ? 0 : 255
    **VCam** after compilation it will produce Bin\x64\Release\VCamx64.dll
    the dll must be registered:
          1. Open console as admin 
          2. cd  PROJECT_FOLDER\Bin\x64\Release\
          3. regsvr32.exe VCamx64.dll
          4. Use the camera in any x64 application that uses Directshow (example google hangouts)


**Next STEPS**
   -Develop a program to classify affective state
        -Provide user interface
        -Use Shared Mem Creator as a template to write the filter id to memory
   -Further develop CVTest 
        -Correctly position overlays on top of the face 
        -Do it efficiently so that frames are not dropped (making the gui very slow)
             Possible options:
                   -Improve face detection speed (don't know whether it can be done or not)
                   -Use two threads:
                       Thread 1: Displays images with overlay without dropping frames
                       Thread 2: Do face detection skipping frames and output coordinates for Thread 1 
                       This option might add some lag but only to the overlay, should be fine if a person is not moving too much
                   -use gpus 
       -Merge CVTest and VCam after CVTest is done
   
   
