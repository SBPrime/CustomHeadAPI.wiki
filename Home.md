# CustomHeadAPI

This plugin provides a simple API that allows you to create a custom player head using a custom texture.

# THIS PLUGIN IS CURRENTLY BROKEN AND THERE IS NO WAY TO FIX IT BECAUSE MOJANG ADDED A WHITELIS ARRAY IN AUTHLIB (IN CODE SIC) OF ALLOWED TEXTURE SERVERS.

## API
### CustomHeadApi class
This is the main plugin class. You can get the instance of this class using the static **getInstance()** (Or any other method that you prefer).

    public class CustomHeadApi extends JavaPlugin {
      public static CustomHeadApi getInstance();
      public IHeadCreator getHeadCreator();
    }

### IHeadCreator class
This is the main API interface. Use it to create a **ItemStack** that contains 1 custom player head. The head texture is set to the provided **url**. The texture needs to by 32x16 pixels.

**Warning:** Remember that the texture needs to by accessible to the players from the internet.

    public interface IHeadCreator {
        /**
         * Create a new GameProfile containing custom
         * player head data
         * @param url The texture url (image 32x16pixel)
         */
        GameProfile createGameProfile(String url);

        /**
         * Create a new item stack that contains a custom 
         * player head
         * @param url The texture url (image 32x16pixel)
         * @return 
         */
        ItemStack createItemStack(String url);

        /**
         * Set the custom player head data directly into
         * the skull tiled entity
         * @param skull The skull block state (use Block.getState() on skull block)
         * @param url The texture url (image 32x16pixel)
         * @return true if update was successful 
         */
        boolean updateSkull(Skull skull, String url);
    }

##Donate
**Programmer:** "an organism that turns caffeine and pizza into software". 

If you like you can buy me a pizza ;)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?business=SB_Prime%40poczta.onet.pl&cmd=_donations&lc=US&item_name=CustomHeadAPI&bn=PP-DonationsBF%3Abtn_donateCC_LG.gif%3ANonHosted&rm=1&no_shipping=1&currency_code=USD)