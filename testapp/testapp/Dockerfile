FROM node:20-alpine
WORKDIR /testapp
# Copy only package files first to leverage Docker cache
COPY package*.json ./
RUN npm install
# Then copy the rest of the source code
COPY . .
CMD [ "npm", "run", "dev", "--", "--host" ]