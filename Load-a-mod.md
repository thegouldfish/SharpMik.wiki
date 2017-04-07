Load a mod

To load a mod a driver must be selected and setup.
There are 2 methods for loading:

One is using the newer wrapper classes

	// Using the MikMod Wrapper Class
	public static void Main()
	{
		MikMod player;
		player = new MikMod();
		player.Init<WavDriver>("cannon.wav");

		Module mod = null;
		mod =  player.LoadModule("cannon.mod");	
	}

The Other is using the static methods similar to how mikmod works	

	// Using the SharpMik static functions directly
	public static void Main()
	{
		ModDriver.LoadDriver<WavDriver>();
		ModDriver.MikMod_Init("cannon.wav");

		Module mod = null;
		mod = ModuleLoader.Load("cannon.mod");
	}

