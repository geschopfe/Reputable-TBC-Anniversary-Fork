# Reputable - TBC Anniversary Edition

This is a fork of the original [Reputable addon by SaltySuggestions](https://www.curseforge.com/wow/addons/reputable/) adapted for World of Warcraft: The Burning Crusade Anniversary servers (2026).

## About This Fork

The original Reputable addon was created for TBC Classic (2021) and stopped working on Anniversary servers due to significant API changes in the WoW client. This fork restores functionality through extensive compatibility updates while maintaining the core features of the original addon.

**⚠️ Important Notes:**
- This fork has **not been extensively tested** across all factions, zones, and features
- Some original functionality has been lost or modified due to API limitations
- You may encounter bugs or issues that weren't present in the original addon
- Please report any problems you find

## What is Reputable?

Reputable is a reputation tracking addon that helps you efficiently gain reputation with all TBC factions. It provides:

- **Comprehensive Quest Lists**: See all available quests that grant reputation for each faction
- **Dungeon Information**: Track which dungeons reward reputation and at what difficulty
- **Daily Quest Tracking**: Monitor daily quest availability and reset times
- **Reputation Progress**: View your current standing and progress toward the next reputation level
- **Turn-in Items**: Identify repeatable turn-in quests for reputation gains
- **World Event Support**: Special tracking for Brewfest, Midsummer, and other seasonal events

## Installation

1. Download the addon files
2. Extract the `Reputable` folder to your `World of Warcraft/_retail_/Interface/AddOns/` directory
3. Restart WoW or type `/reload` in-game
4. Access via minimap button or `/reputable` command

## Known Limitations

Due to fundamental API changes between TBC Classic (2021) and Anniversary servers (2026), the following features from the original addon do **not work** in this fork:

### Major Limitations:
- **❌ No Clickable Hyperlinks**: Quest names, dungeon names, and item links are displayed as plain text. You cannot click them to view details in the original tooltip system
- **❌ No HTML Formatting**: The original addon used rich HTML formatting with tables and complex layouts. This fork displays content as plain text with basic formatting
- **⚠️ Scroll Required**: When opening a faction's details, you need to **scroll down** in the main window to see the full list of reputation sources. The content doesn't automatically scroll to the top

### Minor Limitations:
- **No Interactive Elements**: Features that depended on the SimpleHTML widget (which is broken in Anniversary) don't work
- **Simplified Display**: Some visual polish and formatting from the original has been lost
- **Reputation Bar Integration**: Some features related to tracking with Blizzard's reputation bar may not work as originally intended

## What Works

Despite the limitations, the core functionality is fully operational:

- ✅ Main window opens and displays all faction information
- ✅ Menu navigation works with all factions and categories
- ✅ Quest lists show with reputation gains and status indicators
- ✅ Dungeon information displays with icons
- ✅ Daily quest tracking and reset times
- ✅ Completed quest filtering (checkbox in top-right)
- ✅ Minimap button and right-click options menu
- ✅ Options menu (ESC → Interface → AddOns → Reputable)
- ✅ Color coding for reputation levels and quest states
- ✅ World event tracking (Brewfest, Midsummer, etc.)

## Usage Tips

1. **Scrolling**: After clicking a faction name in the left menu, **scroll down** in the main content area to see the full quest list
2. **Quest Filtering**: Use the checkbox in the top-right corner to show/hide completed quests
3. **Reputation Gains**: Numbers like "+250" or "+500" next to quests show the reputation gained
4. **Quest Status**: 
   - ✓ (checkmark) = Quest completed
   - "You are on this quest" = Currently active quest
   - Grayed out text = Quest not available (level too low, prerequisites not met, etc.)

## Technical Details

### Major API Changes Fixed:
- **SimpleHTML Widget**: Completely replaced with ScrollingMessageFrame due to widget being non-functional
- **CreateFontString**: Updated signature to include drawLayer parameter
- **GetAddOnMetadata**: Migrated to C_AddOns.GetAddOnMetadata
- **Interface Options**: Migrated from InterfaceOptions_AddCategory to Settings API
- **GetGossipAvailableQuests**: Migrated to C_GossipInfo.GetAvailableQuests
- **SetMinResize**: Replaced with SetResizeBounds
- **Various Removed Elements**: Added safety checks for deprecated UI elements (ReputationWatchBar, MainMenuExpBar, etc.)

### What Changed:
- Original addon used SimpleHTML widgets with full HTML rendering, hyperlinks, and rich formatting
- This fork uses ScrollingMessageFrame which only supports plain text with WoW color codes
- All content is converted from HTML to plain text at display time
- Interactive elements (clickable links) were stripped as they're not supported

## Credits

- **Original Author**: SaltySuggestions - [Original Reputable on CurseForge](https://www.curseforge.com/wow/addons/reputable/)
- **TBC Anniversary Fork**: Compatibility updates and modifications for 2026 Anniversary servers
- **Quest Database**: Based on the comprehensive quest and reputation data from the original addon

## Support & Feedback

Since this is an unofficial fork with limited testing:
- Expect bugs and incomplete features
- The original author is not responsible for issues in this fork
- This fork is provided "as-is" for the TBC Anniversary community

## License

This fork maintains the same license terms as the original Reputable addon.

---

**Version**: v1.29-bcc (TBC Anniversary Edition)  
**Last Updated**: February 2026  
**Compatible With**: World of Warcraft - The Burning Crusade Anniversary servers
