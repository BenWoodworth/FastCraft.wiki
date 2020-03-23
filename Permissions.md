# Available Permissions (FastCraft v3)
<table width=100%>
  <tr>
    <th>Default</th>
    <th width=290px>Permission</th>
    <th>Use</th>
  </tr>
  <tr>
    <td>false</td>
    <td>fastcraft.use</td>
    <td>Permission to use FastCraft for crafting</td>
  </tr>
</table>


# Available Permissions (FastCraft v2)
<table width=100%>
  <tr>
    <th>Default</th>
    <th width=290px>Permission</th>
    <th>Use</th>
  </tr>
  <tr>
    <td>false</td>
    <td>fastcraft.use</td>
    <td>Permission to use FastCraft for crafting</td>
  </tr>
  <tr>
    <td>false</td>
    <td>fastcraft.command.*</td>
    <td>Permission to use all non-admin commands</td>
  </tr>
  <tr>
    <td>false</td>
    <td>fastcraft.command.craft</td>
    <td>/fastcraft craft</td>
  </tr>
  <tr>
    <td>false</td>
    <td>fastcraft.command.toggle</td>
    <td>Use the toggle command</td>
  </tr>
  <tr>
    <td>op</td>
    <td>fastcraft.command.toggle.other</td>
    <td>Use the toggle command on another player</td>
  </tr>
  <tr>
    <td>op</td>
    <td>fastcraft.admin.*</td>
    <td>Permission to use all admin commands</td>
  </tr>
  <tr>
    <td>op</td>
    <td>fastcraft.admin.reload</td>
    <td>/fastcraftadmin reload</td>
  </tr>
  <tr>
    <td>false</td>
    <td>fastcraft.blacklist.*</td>
    <td>All blacklist permissions.</td>
  </tr>
  <tr>
    <td>false</td>
    <td>
      fastcraft.blacklist.hash.&lt;entry&gt;<br>
      fastcraft.blacklist.result.&lt;entry&gt;<br>
      fastcraft.blacklist.ingredient.&lt;entry&gt;<br>
    </td>
    <td>
      Bypasses entries in the blacklist config. This permission will have
      different functionality, depending on whether blacklist.yml is being
      used as a blacklist or a whitelist:<br>
      <b>Blacklist</b>: Allow a player to craft blacklisted recipes.<br>
      <b>Whitelist</b>: Disallow a player from crafting whitelisted recipes.
    </td>
  </tr>
</table>
