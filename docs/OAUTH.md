# OAuth Authentication

This skill uses OAuth for secure authentication with Notion. Amp handles the OAuth flow automatically.

## How It Works

### Amp's Built-in OAuth Support

Amp has native support for OAuth-based MCP servers. When the skill connects to `https://mcp.notion.com/mcp`, Amp manages:

- OAuth authorization flow
- Token storage and encryption
- Automatic token refresh
- Secure credential handling

### First-Time Authorization Flow

1. **Skill Invocation**: You request a Notion operation
2. **OAuth Redirect**: Amp detects no valid token and opens your browser
3. **Notion Login**: Sign in to your Notion account (if not already)
4. **Workspace Selection**: Choose which workspaces to grant access
5. **Authorization Grant**: Click "Allow" to authorize Amp
6. **Token Exchange**: Amp receives and stores the OAuth tokens
7. **Operation Continues**: Your original request proceeds

## Token Storage

OAuth tokens are stored securely in:

```
~/.amp/oauth/
```

Tokens are encrypted at rest. Do not share or commit these files.

### Token Lifecycle

- **Access Token**: Short-lived, used for API requests
- **Refresh Token**: Long-lived, used to obtain new access tokens
- **Auto-Refresh**: Amp automatically refreshes expired access tokens

## Troubleshooting

### "Authorization Required" Error

**Cause**: No valid token exists or token has been revoked.

**Solution**: Allow Amp to open your browser and complete the OAuth flow.

### "Access Denied" Error

**Cause**: The requested page/database is not in an authorized workspace.

**Solution**: 
1. Re-authorize with the required workspace
2. Check page sharing settings in Notion

### Token Refresh Failures

**Cause**: Refresh token expired or was revoked.

**Solution**:
1. Remove stored tokens: `rm -rf ~/.amp/oauth/notion*`
2. Retry your operation to trigger fresh authorization

### Browser Doesn't Open

**Cause**: System browser configuration issue.

**Solution**:
1. Check your default browser is set correctly
2. Look for the authorization URL in Amp's output
3. Manually open the URL in your browser

## Revoking Access

To revoke Amp's access to your Notion workspace:

1. Go to [Notion Settings](https://www.notion.so/my-integrations)
2. Find the Amp connection
3. Click "Revoke Access"

Then remove local tokens:

```bash
rm -rf ~/.amp/oauth/notion*
```

## Security Considerations

- Tokens are stored locally and encrypted
- OAuth uses PKCE for enhanced security
- Access is scoped to authorized workspaces only
- No credentials are stored; only OAuth tokens
