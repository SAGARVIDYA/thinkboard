
# Thinkboard

## Deploy on Render

The `render.yaml` Blueprint builds the frontend and runs the Express backend as a
single web service. The backend serves the frontend build in production.

1. In Render, create a new Blueprint from this GitHub repository.
2. Set `MONGO_URI`, `UPSTASH_REDIS_REST_URL`, and `UPSTASH_REDIS_REST_TOKEN`
   as secret environment variables for the service.
3. Deploy the Blueprint.

Do not commit `.env` files or paste their values into source control.
