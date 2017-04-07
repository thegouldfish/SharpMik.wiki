Quick code Sample

    // Opening a file called "cannon.mod" and writing out a wav called "cannon.wav"
    public static void Main()
    {
        MikMod player;
        player = new MikMod();
        player.Init<WavDriver>("cannon.wav");

        Module mod = null;
        mod =  player.Play("cannon.mod");
    }

